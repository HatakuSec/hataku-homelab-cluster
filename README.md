
--------------------------------------------------------------------------------
**SANITISED PUBLIC DEMONSTRATION REPOSITORY**
--------------------------------------------------------------------------------

This repository is a sanitised public demo clone of a private homelab GitOps repository.

**It does NOT represent a real production or homelab environment.**

All sensitive, identifying, or private values have been removed and replaced with placeholders or safe example values.

--------------------------------------------------------------------------------
What this repo demonstrates
--------------------------------------------------------------------------------
- Example Flux GitOps repository layout for Kubernetes
- Use of Kustomize overlays for environment structuring
- HelmRelease resources for application management
- Safe patterns for public sharing of GitOps manifests

--------------------------------------------------------------------------------

# cluster

GitOps: Flux + kustomizations for demonstration

Demo GitOps (k3s + Flux)
========================

Declarative config for a demonstration Kubernetes cluster (k3s). Everything inside the cluster is managed by **Flux** pulling from this repository.


Prerequisites
-------------
*   A running **k3s** cluster (provisioned via an example process).
*   Workstation CLIs:
    *   kubectl
    *   flux (Flux CLI)
    *   sops + age (optional, for secrets)
*   GitHub:
    *   Org: <GITHUB_ORG>
    *   Repo: <REPO>
    *   Either a PAT with repo scope **or** organisation policy that allows repo **deploy keys**.

Kubeconfig (workstation)
------------------------

Copy kubeconfig from the server and point it at the server's LAN IP (`<LAN_IP>`).
```
# from your workstation
scp <USER>@<LAN_IP>:/etc/rancher/k3s/k3s.yaml ~/.kube/demo

# macOS sed needs the empty -i arg
sed -i '' 's/127\.0\.0\.1/<LAN_IP>/' ~/.kube/demo

# merge into default kubeconfig and name the context "demo"
KUBECONFIG=$HOME/.kube/config:$HOME/.kube/demo kubectl config view --flatten > /tmp/k && mv /tmp/k ~/.kube/config
kubectl config rename-context default demo 2>/dev/null || true

# sanity check
kubectl --context demo get nodes -o wide
```
Bootstrap Flux (one-time)
-------------------------

> Run from your workstation. Use **one** of the two methods below.

### Method A --- HTTPS with PAT (works even if deploy keys are disabled)
```
export GITHUB_TOKEN=<your PAT with repo scope>

flux bootstrap github\
  --context=homelab\
  --owner=hataku-homelab\
  --repository=cluster\
  --branch=main\
  --path=clusters/homelab\
  --personal=false\
  --token-auth`
```
### Method B --- SSH deploy key (preferred, no PAT in cluster)

1.  Ensure org policy allows **deploy keys** for private repos.
2.  Run bootstrap:
```
flux bootstrap github\
  --context=homelab\
  --owner=hataku-homelab\
  --repository=cluster\
  --branch=main\
  --path=clusters/homelab\
  --personal=false`
```
### Verify
```
kubectl -n flux-system get pods
flux --context=homelab get sources git
flux --context=homelab get kustomizations`
```
All Flux controllers should be **Running**, and **GitRepository/flux-system** + **Kustomization/flux-system** should be **Ready**.
* * * * *

Day-to-day
----------
-   Make changes in this repo.
-   Commit & push to `main`.
-   Flux pulls and reconciles automatically.

**Useful commands:**
```
# status
flux --context=homelab get sources git
flux --context=homelab get kustomizations -A
```
# force a sync
```
flux --context=homelab reconcile source git flux-system
flux --context=homelab reconcile kustomization flux-system`
```
* * * * *
Troubleshooting
---------------
-   **Context issues**
```
    kubectl config use-context homelab
    flux --context=homelab get kustomizations`
```
-   **API unreachable from laptop**\
    Ensure kubeconfig points at `https://<IP>:6443`.
-   **MetalLB IPs not assigning**\
    Verify `IPAddressPool` matches your LAN and the range isn't in use.
-   **ARC not creating runners**\
    Check controller/listener pods in `arc-systems` and `arc-runners`. Verify GitHub App secret values.
* * * * *
Disaster recovery
-----------------
1.  Rebuild host with Ansible (`ubuntu-server-provision`).
2.  Install k3s (role handles it).
3.  Recreate kubeconfig on workstation.
4.  Bootstrap Flux (PAT or SSH).
5.  Flux reconciles everything from this repo.