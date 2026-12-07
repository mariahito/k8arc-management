# Private-repository change-to-deployment via GitOps (Flux) with Azure DevOps + Workload Identity

This is the **Azure DevOps alternative** to `CICD-RUNBOOK.md` (which covers
GitHub). Use this runbook instead of that one if your private repository
lives in **Azure DevOps (ADO)** rather than GitHub. Pick whichever matches
your repo — both are supported options, not a progression from one to the
other.

> **Verified end-to-end (December 7, 2026)** on a vanilla `kubeadm` cluster
> that was also Rancher-managed and Azure Arc-connected. Steps 1-12
> completed successfully as written, with three gaps found and fixed live;
> they are now documented inline below and summarized here:
>
> 1. **Step 1's `az login` identity needs ADO org membership just to run
>    `az devops`/`az repos` commands at all** (separate from, and in
>    addition to, Step 9's requirement). Azure RBAC (e.g. Contributor on
>    the resource group) is not sufficient — `az devops project show` and
>    similar calls fail with `TF401444: Please sign-in at least once ... in
>    a web browser` until that identity exists as an ADO org member.
>
>    If you're using a VM managed identity for `az login --identity` (to
>    avoid interactive/device-code sign-in hitting Conditional Access), run
>    this **before Step 1**, from your own workstation (already
>    interactively signed in as a human org Owner/PCA account) — same
>    reasoning as Step 9's note below:
>    ```bash
>    # On your own workstation, NOT the control-plane node:
>    az account show --query user.name -o tsv   # confirm you're the right account
>
>    RESOURCE_GROUP="<resource-group-containing-your-Arc-cluster>"
>    CP_NODE_VM_NAME="<your-control-plane-node's-Azure-VM-name>"
>    ADO_ORG_NAME="<your-Azure-DevOps-organization-name>"
>    ADO_PROJECT="<your-Azure-DevOps-project-name>"
>
>    # Get the VM's system-assigned managed identity principal ID. If you
>    # instead use a user-assigned identity, replace this line with:
>    #   NODE_PRINCIPAL_ID=$(az identity show -g "$RESOURCE_GROUP" --name "<identity-name>" --query principalId -o tsv)
>    NODE_PRINCIPAL_ID=$(az vm identity show -g "$RESOURCE_GROUP" -n "$CP_NODE_VM_NAME" --query principalId -o tsv)
>    echo "$NODE_PRINCIPAL_ID"   # confirm non-empty before continuing
>
>    ADO_PROJECT_ID=$(az devops project show --organization "https://dev.azure.com/${ADO_ORG_NAME}/" --project "$ADO_PROJECT" --query id -o tsv)
>    ADO_TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv)
>
>    curl -s -X POST \
>      "https://vsaex.dev.azure.com/${ADO_ORG_NAME}/_apis/serviceprincipalentitlements?api-version=7.1-preview.1" \
>      -H "Authorization: Bearer ${ADO_TOKEN}" -H "Content-Type: application/json" \
>      -d '{
>        "accessLevel": { "accountLicenseType": "express" },
>        "projectEntitlements": [
>          { "group": { "groupType": "projectContributor" },
>            "projectRef": { "id": "'"${ADO_PROJECT_ID}"'" } }
>        ],
>        "servicePrincipal": {
>          "origin": "aad", "originId": "'"${NODE_PRINCIPAL_ID}"'",
>          "subjectKind": "servicePrincipal"
>        }
>      }'
>    ```
>    Confirm `"isSuccess":true` in the response, then go back to the
>    control-plane node and continue with Step 1 as written — `az devops
>    project show` will now succeed there.
>    (Identical shape to Step 9's `curl` — only the `originId` differs: the
>    *node's* identity here, vs. the *workload* identity in Step 9.)
> 2. **Step 6's token invalidation is broader than stated.** The warning
>    correctly calls out Arc agent pods, but *every* pod already running
>    before the `kube-apiserver` issuer edit is affected — "Running"
>    status does **not** mean the token is still valid; a pod keeps running
>    fine until the next time it actually calls the API server. Two
>    concrete failures this caused in testing, both confirmed live:
>
>    - **Rancher's `cattle-cluster-agent`** (if the cluster is also
>      Rancher-managed): `kubectl get pods -A | grep -v Running` showed it
>      in `Error`/repeated restarts after the Step 6 patch. Fix:
>      ```bash
>      kubectl -n cattle-system delete pods --all
>      ```
>      Confirmed back to `Running` within ~60s afterward.
>    - **The `azure-wi-webhook-controller-manager` pods deployed in Step 5
>      itself** — these predate the issuer change too, but stay `Running`
>      and *look* healthy. The breakage only surfaces downstream: Step 8's
>      `az k8s-extension create` hangs/fails deep into the Helm install
>      with an opaque `context deadline exceeded` / `net/http: request
>      canceled` calling the webhook. The real cause — webhook pods
>      `Unauthorized` against the API server — only shows up in
>      `kubectl logs -n arc-workload-identity -l app=workload-identity-webhook`,
>      not in the extension's own error message. Fix, **before Step 8**:
>      ```bash
>      kubectl -n arc-workload-identity delete pods --all
>      ```
>
>    Treat this as a general rule, not an exhaustive list: after Step 6,
>    force-refresh every namespace with pods that predate the issuer
>    change, not just the ones the runbook names.
> 3. **Step 9 needs a stricter permission than it states, on a *different*
>    identity than Steps 1-8.** "Organization Settings → Users" access
>    (org Owner/PCA) is required on the identity whose token calls the
>    entitlements API — Project Contributor/RBAC-Contributor (enough for
>    everything else) gets `Access Denied: ... needs ... Manage group
>    membership ... permission bits required: 8`. In practice this means
>    running Step 9's `curl` from a session authenticated as an actual org
>    admin (e.g. your own interactively-authenticated session), not
>    necessarily the same `az login --identity` session used on the
>    control-plane node for Steps 1-8.

This runbook deploys an application to an **already Arc-connected
cluster**, from a **private** Azure DevOps repository, authenticated
**credential-free** via Azure Workload Identity Federation — no PAT, no
Basic-auth secret, nothing stored in the cluster at all. This path **only
works if the `microsoft.flux` extension is not already installed on the
cluster** — it must be installed fresh with workload-identity settings from
the start (see Step 8). If this cluster already has Flux installed (for
example, you already followed `CICD-RUNBOOK.md`), that install cannot be
converted in place; this runbook assumes a cluster where Flux has never
been installed.

All commands below use Bash, run from the **control-plane node itself**
over SSH (or through a bastion if your control-plane node only has a
private IP) — several steps edit a local file on that node and must run
there, so for consistency every step in this runbook runs there. Azure CLI
and `kubectl` must both be available and authenticated on that node
(`az login`, and a working `~/.kube/config` or `KUBECONFIG` pointing at
this cluster). Azure DevOps CLI commands also run there using the same
`az login` session.

> **Getting an SSH session on the control-plane node.** If it has a
> directly reachable IP/hostname:
> ```bash
> ssh <user>@<control-plane-node>
> ```
> If it only has a private IP (typical when it's behind a jump host/bastion
> on an isolated subnet), hop through the bastion in one command:
> ```bash
> ssh -J <bastion-user>@<bastion-host> <user>@<control-plane-private-ip>
> ```
> or, if your SSH client doesn't support `-J`, do it as two interactive
> hops instead — connect to the bastion first, then from *that* session SSH
> onward to the control-plane node's private IP (this requires a copy of
> your private key, or an SSH-agent-forwarded (`-A`) key, to be usable from
> the bastion itself).

## 1. Set values and verify both targets

```bash
az login
az extension add --name connectedk8s --upgrade
az extension add --name k8s-extension --upgrade
az extension add --name k8s-configuration --upgrade
az extension add --name azure-devops --upgrade

export SUBSCRIPTION_ID="<your-Azure-subscription-id>"
export RESOURCE_GROUP="<resource-group-containing-your-Arc-cluster>"
export CLUSTER_NAME="<your-Arc-cluster-name>"
export LOCATION="<your-cluster-region>"   # e.g. centralus
export ADO_ORG_NAME="<your-Azure-DevOps-organization-name>"     # the short name, e.g. "contoso" (not the full URL)
export ADO_ORG="https://dev.azure.com/$ADO_ORG_NAME/"
export ADO_PROJECT="<your-Azure-DevOps-project-name>"
export ADO_REPO="<your-Azure-DevOps-repository-name>"
export REPO_URL="$ADO_ORG$ADO_PROJECT/_git/$ADO_REPO"
export CONFIG_NAME="ado-cicd-demo"
export CONFIG_NAMESPACE="demo-config"
export KUSTOMIZATION_NAME="$CONFIG_NAME-demo-config"

az account set --subscription "$SUBSCRIPTION_ID"
az account show --query "{name:name,id:id}" -o table
az connectedk8s show -g "$RESOURCE_GROUP" -n "$CLUSTER_NAME" \
  --query "{name:name,connectivity:connectivityStatus,state:provisioningState,distribution:distribution}" -o table
az devops configure --defaults organization="$ADO_ORG" project="$ADO_PROJECT"
az devops project show --project "$ADO_PROJECT" --query "{name:name,id:id}" -o table
kubectl config current-context
kubectl get nodes
```

Skip sign-in commands if already authenticated. Stop if the account,
cluster, or Kubernetes context is wrong or any command fails. You need
Azure permissions to manage identities, extensions, and configurations;
Kubernetes permissions to create namespaces and inspect cluster-scoped
resources; and your Azure DevOps organization account needs permission to
manage Organization Settings → Users (org Owner, Project Collection
Administrator, or an equivalent custom role) — required later in Step 9.
The cluster needs outbound access to Azure, to `login.microsoftonline.com`,
and to `dev.azure.com`/your ADO organization.

> **This runbook assumes your Azure DevOps organization is Microsoft Entra
> ID-connected.** Confirm under Organization Settings → Microsoft Entra ID
> in the Azure DevOps web portal before continuing — a non-Entra-connected
> (Microsoft-account-only) organization cannot accept a managed identity as
> a member, and nothing below will work.

## 2. Prepare Azure providers

Same provider registrations the GitHub flow needs — not specific to Azure
DevOps:

```bash
az provider show -n Microsoft.Kubernetes --query registrationState -o tsv
az provider show -n Microsoft.KubernetesConfiguration --query registrationState -o tsv
az provider register -n Microsoft.Kubernetes --wait
az provider register -n Microsoft.KubernetesConfiguration --wait

az k8s-extension list -g "$RESOURCE_GROUP" -c "$CLUSTER_NAME" -t connectedClusters -o table
```

Confirm `microsoft.flux` is **absent** from that list before continuing —
this runbook installs it fresh in Step 8 with workload-identity settings
that cannot be added to an already-existing plain install.

## 3. Prepare the private repository

> **Optional — a pre-flight sanity check, not a requirement for the GitOps
> pipeline itself.** Nothing here is read by later steps; skip it if your
> repository and its GitOps manifest path are already known-good.

This procedure expects your repository to already contain a GitOps
manifest path (e.g. `./gitops/demo`) that Flux will apply.

```bash
az repos show --project "$ADO_PROJECT" --repository "$ADO_REPO" \
  --query "{name:name,defaultBranch:defaultBranch,isDisabled:isDisabled}" -o table
git clone "$REPO_URL"
cd "$ADO_REPO"
git switch main
find . -maxdepth 3 -name "*.yaml" -o -name "*.yml"
```

Expected: repository reachable, `main` branch, and a manifest path you can
identify. If `git clone`/`git switch` prompts for credentials, authenticate
with `az devops login` (a PAT) first — this is only for this read-only
pre-flight clone; it has no bearing on how Flux itself authenticates later.

## 4. Enable the OIDC issuer on the Arc connection

```bash
az connectedk8s update --name "$CLUSTER_NAME" --resource-group "$RESOURCE_GROUP" \
  --subscription "$SUBSCRIPTION_ID" --enable-oidc-issuer --only-show-errors -o json

export ISSUER_URL=$(az connectedk8s show --name "$CLUSTER_NAME" --resource-group "$RESOURCE_GROUP" \
  --query oidcIssuerProfile.issuerUrl -o tsv)
echo "$ISSUER_URL"
```

> If this returns `provisioningState: Failed` with a transient
> service-unavailable/health-check error, simply re-run the same command —
> it typically succeeds on retry.

Verify the issuer's discovery document is actually reachable before
continuing — a newly enabled issuer can take a short time to publish:

```bash
curl -sf "${ISSUER_URL}.well-known/openid-configuration" | head -c 200
```

If this returns a 404 ("container does not exist"), the issuer isn't fully
published yet; re-running `az connectedk8s update --enable-oidc-issuer`
again (triggers a full agent redeploy) typically resolves it within about a
minute.

## 5. Enable Arc workload identity on the connected cluster

```bash
az connectedk8s update --name "$CLUSTER_NAME" --resource-group "$RESOURCE_GROUP" \
  --subscription "$SUBSCRIPTION_ID" --enable-workload-identity --only-show-errors \
  --query "securityProfile.workloadIdentity" -o json
```

> **Microsoft's published prerequisites for this flag list only K3s,
> AKS-enabled-by-Arc, Red Hat OpenShift, VMware Tanzu TKGm, and AKS Edge
> Essentials** — a plain `kubeadm` cluster (and likely other self-managed
> distributions) is **not** on that list. It is, however, **confirmed
> working on a self-managed `kubeadm` cluster** — tested live: the command
> succeeds, `securityProfile.workloadIdentity.enabled` reports `true`, and
> it deploys a real mutating admission webhook. Treat it as working-but-
> undocumented for self-managed clusters, not officially supported.

Verify the webhook actually deployed:

```bash
kubectl get mutatingwebhookconfigurations
kubectl get pods -n arc-workload-identity
```

Expected: `azure-wi-webhook-mutating-webhook-configuration`, and two
`azure-wi-webhook-controller-manager-*` pods `Running` in the
`arc-workload-identity` namespace. If these are absent, stop — nothing
past this point will authenticate without this webhook present.

## 6. Configure `kube-apiserver` with the new issuer

**Applies only to self-managed Kubernetes clusters where you control the
`kube-apiserver` static pod manifest** (not applicable to AKS, which wires
this automatically). Run this on the control-plane node, as root
(`sudo`) — back up the manifest first; kubelet auto-restarts the apiserver
pod when the manifest changes.

> **`$ISSUER_URL` does not survive a new SSH session or a new terminal.**
> If you reconnected since Step 4, re-fetch it with the same command Step 4
> used — it reads back from Azure, so it doesn't matter that the shell
> variable itself didn't carry over:
> ```bash
> export ISSUER_URL=$(az connectedk8s show --name "$CLUSTER_NAME" --resource-group "$RESOURCE_GROUP" \
>   --query oidcIssuerProfile.issuerUrl -o tsv)
> echo "$ISSUER_URL"   # confirm it's non-empty before proceeding
> ```

```bash
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak
sudo sed -i "s#--service-account-issuer=.*#--service-account-issuer=${ISSUER_URL}#" /etc/kubernetes/manifests/kube-apiserver.yaml
```

> **Do not put the backup file inside `/etc/kubernetes/manifests/`.** That
> directory is scanned by kubelet for static pod manifests — a stray copy
> left there (even with a different extension) risks confusing which
> manifest kubelet actually applies. The `cp` command above writes the
> backup to `/root/`, outside that directory, for exactly this reason.

Confirm the **running process**, not just the file, reflects the change —
a manifest edit doesn't always trigger an immediate kubelet restart:

```bash
ps aux | grep kube-apiserver | grep -o "service-account-issuer=[^ ]*"
```

If this still shows the old issuer after ~30 seconds, force kubelet to
reload it:

```bash
sudo systemctl restart kubelet
sleep 20
ps aux | grep kube-apiserver | grep -o "service-account-issuer=[^ ]*"
kubectl get nodes
```

> **After this change, every pod's existing Kubernetes API token becomes
> invalid — not just the Azure federation token.** Any pod already running
> before this change was minted a ServiceAccount token with the *old*
> issuer in its `iss` claim; `kube-apiserver` now rejects it
> (`the server has asked for the client to provide credentials`). This hit
> the Arc agent pods and would hit Flux's pods too once installed (Step 8).
> Confirm cluster-critical pods are still healthy, and recreate any that
> aren't so they mount a fresh token:
> ```bash
> kubectl get pods -A | grep -v Running
> # for any affected namespace/deployment:
> kubectl -n <namespace> delete pods --all
> ```
> **A `Running` status here does not mean the token is still valid** — a
> pod with a stale token keeps running (it isn't killed), it just gets
> `Unauthorized` the next time it actually calls the API server. This is
> easy to miss because nothing looks broken until something downstream
> fails. **Explicitly force-refresh `arc-workload-identity` too** — those
> `azure-wi-webhook-controller-manager` pods were deployed in Step 5,
> before this issuer change, and a stale token there causes Step 8's Flux
> install to hang/fail with a confusing `context deadline exceeded` calling
> the webhook (the actual `Unauthorized` only shows up in
> `kubectl logs -n arc-workload-identity -l app=workload-identity-webhook`):
> ```bash
> kubectl -n arc-workload-identity delete pods --all
> ```
> Do the same for any other pre-existing controller namespace on this
> cluster (e.g. `cattle-system` if it's also Rancher-managed).
> Also check `kube-proxy` specifically — restarting `kube-apiserver` can
> break its routing to the API server's own ClusterIP:
> ```bash
> curl -sk https://10.96.0.1:443/version
> ```
> If this hangs or refuses the connection, force a resync:
> ```bash
> kubectl -n kube-system rollout restart daemonset/kube-proxy
> ```

## 7. Create a managed identity and federate it to Flux's own service account

> **`<identity-name>` below is a name you choose** (this runbook uses
> `arc-flux-ado-identity` as its example) — it's referenced again only in
> this same step's federated-credential command and in cleanup at the end.
> **`<federated-credential-name>` is also a name you choose** — referenced
> again only in the cleanup command at the end.

Unlike a custom Secret-syncing setup, **no Key Vault is needed for this
path** — the managed identity itself is the credential, federated directly
to Flux's own built-in `source-controller` service account (not a
service account you create):

```bash
export IDENTITY_NAME="<identity-name>"
az identity create --name "$IDENTITY_NAME" --resource-group "$RESOURCE_GROUP" --location "$LOCATION"
export IDENTITY_CLIENT_ID=$(az identity show -g "$RESOURCE_GROUP" --name "$IDENTITY_NAME" --query clientId -o tsv)
export IDENTITY_PRINCIPAL_ID=$(az identity show -g "$RESOURCE_GROUP" --name "$IDENTITY_NAME" --query principalId -o tsv)
export TENANT_ID=$(az account show --query tenantId -o tsv)

az identity federated-credential create --name <federated-credential-name> \
  --identity-name "$IDENTITY_NAME" --resource-group "$RESOURCE_GROUP" \
  --issuer "$ISSUER_URL" \
  --subject "system:serviceaccount:flux-system:source-controller" \
  --audience api://AzureADTokenExchange
```

> A newly created identity can take ~30-60 seconds to replicate in Entra ID
> — if the federated-credential command fails with "identity not found",
> just wait and retry.

## 8. Install `microsoft.flux` with workload identity enabled (fresh install)

This is the one place this path structurally diverges from a normal Flux
install: the extension must be created **with** these settings from the
start.

```bash
az k8s-extension create --resource-group "$RESOURCE_GROUP" --cluster-name "$CLUSTER_NAME" \
  --cluster-type connectedClusters --name flux --extension-type microsoft.flux \
  --config workloadIdentity.enable=true \
  workloadIdentity.azureClientId="$IDENTITY_CLIENT_ID" \
  workloadIdentity.azureTenantId="$TENANT_ID"
```

Verify the label landed on Flux's own `source-controller` pod and that it
actually received the federation env vars/token volume:

```bash
kubectl -n flux-system get pod -l app=source-controller \
  -o jsonpath='{.items[0].metadata.labels.azure\.workload\.identity/use}{"\n"}'
kubectl -n flux-system get pod -l app=source-controller \
  -o jsonpath='{.items[0].spec.containers[0].env[?(@.name=="AZURE_CLIENT_ID")].value}{"\n"}'
```

Expected: `"true"`, and the identity's client ID (matching
`$IDENTITY_CLIENT_ID`). If the env var is empty, the webhook from Step 5
isn't injecting into this pod — confirm Step 5's webhook pods are healthy
and that this pod actually restarted after the extension install.

## 9. Add the managed identity as an Azure DevOps organization user

Azure DevOps doesn't use Entra application permissions for this — the
identity must be explicitly added as an organization member, the same as
any other user, via the Service Principal Entitlements API (there's no
`az devops` CLI command that accepts a non-email identity for this):

> **This step needs a stricter permission than the rest of the runbook, on
> a potentially *different* identity than the one used in Steps 1-8.**
> `ADO_TOKEN` below must belong to an identity with org Owner/Project
> Collection Administrator rights — Project Contributor (sufficient for
> every other `az devops`/`az repos` call in this runbook) is **not**
> enough and fails with:
> `Access Denied: ... needs ... Manage group membership ... permission
> bits required: 8`.
>
> If Steps 1-8 ran under a VM managed identity (`az login --identity`)
> that only has project-level ADO access, **run the exact commands below
> from a separate machine instead** — your own workstation, already
> interactively signed in as a human account that is an org Owner/PCA.
> None of this requires the control-plane node or its kubeconfig; it is
> pure Azure/ADO API calls, so any machine with `az` CLI works:
>
> ```bash
> # On your own workstation (NOT the control-plane node), already signed
> # in as a human org-admin account (az login, interactive):
> az account show --query user.name -o tsv   # confirm you're the right account
>
> # Re-declare the same values Step 1 set on the control-plane node:
> RESOURCE_GROUP="<resource-group-containing-your-Arc-cluster>"
> IDENTITY_NAME="<identity-name>"             # the name you chose in Step 7
> ADO_ORG_NAME="<your-Azure-DevOps-organization-name>"
> ADO_PROJECT="<your-Azure-DevOps-project-name>"
>
> # Fetch the workload identity's principal ID remotely (just needs Azure
> # read access to that identity resource, not node access):
> IDENTITY_PRINCIPAL_ID=$(az identity show -g "$RESOURCE_GROUP" --name "$IDENTITY_NAME" --query principalId -o tsv)
> echo "$IDENTITY_PRINCIPAL_ID"   # confirm non-empty before continuing
>
> ADO_PROJECT_ID=$(az devops project show --organization "https://dev.azure.com/${ADO_ORG_NAME}/" --project "$ADO_PROJECT" --query id -o tsv)
> ADO_TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv)
>
> curl -s -X POST \
>   "https://vsaex.dev.azure.com/${ADO_ORG_NAME}/_apis/serviceprincipalentitlements?api-version=7.1-preview.1" \
>   -H "Authorization: Bearer ${ADO_TOKEN}" -H "Content-Type: application/json" \
>   -d '{
>     "accessLevel": { "accountLicenseType": "express" },
>     "projectEntitlements": [
>       { "group": { "groupType": "projectContributor" },
>         "projectRef": { "id": "'"${ADO_PROJECT_ID}"'" } }
>     ],
>     "servicePrincipal": {
>       "origin": "aad", "originId": "'"${IDENTITY_PRINCIPAL_ID}"'",
>       "subjectKind": "servicePrincipal"
>     }
>   }'
> ```
>
> The response's `isSuccess: true` confirms it worked. The status may
> still show `"pending"` if you poll it back (see verification below) —
> that's expected and does **not** mean it failed; Step 10's actual Flux
> sync is the real proof it took effect.

The block below is the runbook's original command, kept for reference —
**skip it and use the workstation version above instead** if your
control-plane session doesn't have org-admin ADO rights:

```bash
export ADO_PROJECT_ID=$(az devops project show --project "$ADO_PROJECT" --query id -o tsv)
export ADO_TOKEN=$(az account get-access-token --resource 499b84ac-1321-427f-aa17-267ca6975798 --query accessToken -o tsv)

curl -s -X POST \
  "https://vsaex.dev.azure.com/${ADO_ORG_NAME}/_apis/serviceprincipalentitlements?api-version=7.1-preview.1" \
  -H "Authorization: Bearer ${ADO_TOKEN}" -H "Content-Type: application/json" \
  -d '{
    "accessLevel": { "accountLicenseType": "express" },
    "projectEntitlements": [
      { "group": { "groupType": "projectContributor" },
        "projectRef": { "id": "'"${ADO_PROJECT_ID}"'" } }
    ],
    "servicePrincipal": {
      "origin": "aad",
      "originId": "'"${IDENTITY_PRINCIPAL_ID}"'",
      "subjectKind": "servicePrincipal"
    }
  }' | tee /tmp/ado-sp-entitlement.json

export ADO_SP_ENTITLEMENT_ID=$(jq -r '.operationResult.servicePrincipalId' /tmp/ado-sp-entitlement.json)
echo "$ADO_SP_ENTITLEMENT_ID"
```

> `"accountLicenseType": "express"` is Azure DevOps' internal name for
> **Basic** access — required for Repos access (**Stakeholder access
> explicitly cannot read Git repos**, so don't change this to
> `"stakeholder"`). `"groupType": "projectContributor"` grants read/write
> on the project; use `"projectReader"` instead if your Flux configuration
> only needs to read the repo (no write-back).

Verify it landed, and that `projectEntitlements` actually shows your
project (this can briefly report `"status": "pending"` before settling):

```bash
curl -s "https://vsaex.dev.azure.com/${ADO_ORG_NAME}/_apis/serviceprincipalentitlements/${ADO_SP_ENTITLEMENT_ID}?api-version=7.1-preview.1" \
  -H "Authorization: Bearer ${ADO_TOKEN}" | jq '{status: .accessLevel.status, projects: .projectEntitlements}'
```

## 10. Create the Azure configuration with the Azure DevOps provider (credential-free)

**New configuration only.** Check `az k8s-configuration flux list` before
creating anything. Cluster scope grants broad reconciliation permissions
for this demo. `prune=true` permits deletion of resources removed from
Git. Notice there is **no `--local-auth-ref` here at all** — that's the
entire point of this path; nothing authenticates with a stored secret.

> **`name=demo-config` and `path=./gitops/demo` below are specific to this
> demo repository's folder layout — find the equivalent values in YOUR
> repo first (see Step 3).** `path` is the directory containing the
> manifests you want Flux to apply; `name=demo-config` is just an internal
> label Flux uses to track this Kustomization and has no connection to
> your repo's contents — keep it, or pick any name you prefer.

```bash
az k8s-configuration flux create \
  --subscription "$SUBSCRIPTION_ID" -g "$RESOURCE_GROUP" -c "$CLUSTER_NAME" \
  -t connectedClusters -n "$CONFIG_NAME" --namespace "$CONFIG_NAMESPACE" \
  --scope cluster --url "$REPO_URL" --branch main --provider azure \
  --kustomization name=demo-config path=./gitops/demo prune=true
```

## 11. Verify fetch, reconciliation, and application rollout

Creation success alone is not deployment success.

```bash
kubectl -n "$CONFIG_NAMESPACE" get gitrepositories,kustomizations
kubectl -n "$CONFIG_NAMESPACE" wait "gitrepository/$CONFIG_NAME" --for=condition=ready --timeout=300s
kubectl -n "$CONFIG_NAMESPACE" wait "kustomization/$KUSTOMIZATION_NAME" --for=condition=ready --timeout=300s
kubectl -n "$CONFIG_NAMESPACE" get gitrepository "$CONFIG_NAME" \
  -o 'jsonpath={.spec.provider}{"\n"}{.status.artifact.revision}{"\n"}'
az k8s-configuration flux show --subscription "$SUBSCRIPTION_ID" \
  -g "$RESOURCE_GROUP" -c "$CLUSTER_NAME" -t connectedClusters -n "$CONFIG_NAME" \
  --query '{compliance:complianceState,error:errorMessage}' -o json
```

Expected: both Ready, provider `azure`, a Git SHA, and Azure `Compliant`
(Azure status can lag reconciliation). On failure, inspect conditions
without displaying secrets (there are none to accidentally display on this
path, but the Git SHA and URLs are still visible):

```bash
kubectl -n "$CONFIG_NAMESPACE" describe gitrepository "$CONFIG_NAME"
kubectl -n "$CONFIG_NAMESPACE" describe kustomization "$KUSTOMIZATION_NAME"
```

If the `Ready` condition shows `AADSTS700211: No matching federated
identity record found for presented assertion issuer
'https://kubernetes.default.svc.cluster.local'`, the apiserver is still
minting tokens with the default issuer — go back to Step 6 and confirm the
**running process** (not just the manifest file) reflects the new issuer,
then delete the `source-controller` pod to force a fresh token:

```bash
kubectl -n flux-system delete pod -l app=source-controller
```

Then list what your manifests actually created (their names/namespace are
yours, not this demo's):

```bash
kubectl get namespaces
kubectl get all -A | grep -i <your-expected-resource-name>
```

## 12. Confirm Flux keeps reconciling on new commits

A one-time successful sync isn't proof this behaves like a normal GitOps
pipeline — confirm a **new** commit is picked up without any further
intervention:

```bash
git clone "$REPO_URL" /tmp/ado-flux-verify
cd /tmp/ado-flux-verify
echo "# verify $(date -u +%Y%m%dT%H%M%SZ)" >> gitops/demo/README.md   # or any trivial, safe change in your manifest path
git add -A
git commit -m "Verify Flux reconciliation"
git push
```

Flux polls on its own `--sync-interval` (10 minutes by default); to avoid
waiting, force an immediate reconcile:

```bash
kubectl -n "$CONFIG_NAMESPACE" annotate gitrepository "$CONFIG_NAME" \
  reconcile.fluxcd.io/requestedAt="$(date +%s)" --overwrite
sleep 15
kubectl -n "$CONFIG_NAMESPACE" get gitrepository "$CONFIG_NAME" \
  -o jsonpath='{.status.artifact.revision}{"\n"}'
```

Expected: the revision shown matches the commit SHA `git push` just
reported. This confirms ongoing, credential-free reconciliation — not just
the initial sync.

## Cleanup (tearing down a test, or reverting this path)

```bash
az k8s-configuration flux delete --subscription "$SUBSCRIPTION_ID" \
  -g "$RESOURCE_GROUP" -c "$CLUSTER_NAME" -t connectedClusters -n "$CONFIG_NAME" --yes

az k8s-extension delete --cluster-name "$CLUSTER_NAME" --cluster-type connectedClusters \
  --resource-group "$RESOURCE_GROUP" --name flux --yes

curl -s -X DELETE \
  "https://vsaex.dev.azure.com/${ADO_ORG_NAME}/_apis/serviceprincipalentitlements/${ADO_SP_ENTITLEMENT_ID}?api-version=7.1-preview.1" \
  -H "Authorization: Bearer ${ADO_TOKEN}"

az identity federated-credential delete --name <federated-credential-name> \
  --identity-name "$IDENTITY_NAME" --resource-group "$RESOURCE_GROUP" --yes
az identity delete --name "$IDENTITY_NAME" --resource-group "$RESOURCE_GROUP"
```

(Use the exact same `<federated-credential-name>` and `$IDENTITY_NAME` you
chose in Step 7.) Restore `kube-apiserver.yaml` from the Step 6 backup if
you want to fully revert the issuer change — note this invalidates
in-cluster tokens again, with the same pod-recreation requirement as Step
6. Disabling `--enable-workload-identity`/`--enable-oidc-issuer` has no
simple disable flag documented; leaving them enabled is harmless if unused.
