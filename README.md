# eks-gitops-platform-config

Deployment configuration for the shop-api platform. Argo CD watches this repository and applies what it contains to the cluster. Nothing here is applied by hand, except the one-time bootstrap step.

This is the second of two repositories:

- [eks-gitops-platform](https://github.com/sinex-cloud/eks-gitops-platform): application code, infrastructure code, CI pipeline and test results.
- eks-gitops-platform-config (this repository): what runs in the cluster.

## Layout

| Path | Contents |
|---|---|
| `charts/<app>/` | Helm chart for one application |
| `envs/<env>/<app>/values.yaml` | Settings for one application in one environment |
| `apps/<env>/<app>.yaml` | Argo CD Application: what Argo CD deploys, from where, and into which namespace |
| `bootstrap/<env>/root.yaml` | Root Application. Applied once by hand, it creates every Application in `apps/<env>/` |

Environments: `local` (kind) and `eks` (Amazon EKS).

## Bootstrap a cluster

Requires a running cluster, `kubectl` and `helm`.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd --namespace argocd --create-namespace --version 10.20.4 --values envs/local/argocd/values.yaml --wait
kubectl create namespace monitoring
kubectl create secret generic grafana-admin --namespace monitoring --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 18)"
kubectl apply --filename bootstrap/local/root.yaml
```

Argo CD then deploys everything in `apps/local/`.
