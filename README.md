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

## Bootstrap the EKS cluster

Requires the cluster from `infra/` in the [platform repository](https://github.com/sinex-cloud/eks-gitops-platform), a kubectl context named `gitops-eks` (`aws eks update-kubeconfig --region eu-north-1 --name gitops-eks --alias gitops-eks`) and `helm`.

1. Set `vpcId` in `envs/eks/aws-load-balancer-controller/values.yaml` to the output of `terraform output -raw vpc_id`, then commit and push. Terraform creates a new VPC on every rebuild, and the controller cannot read the ID from the node metadata.
2. Install Argo CD and create the root application:

```bash
helm upgrade --install argocd argo/argo-cd --kube-context gitops-eks --namespace argocd --create-namespace --version 10.20.4 --values envs/eks/argocd/values.yaml --wait
kubectl --context gitops-eks create namespace monitoring
kubectl --context gitops-eks create secret generic grafana-admin --namespace monitoring --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 18)"
kubectl --context gitops-eks apply --filename bootstrap/eks/root.yaml
```

Argo CD then deploys everything in `apps/eks/`, and the Application Load Balancer appears when `shop-api` syncs.

Two things differ from the local environment:

- CI updates the image tag in `envs/local` only. On EKS the tag in `envs/eks/shop-api/values.yaml` is changed by a commit to this repository.
- If `shop-api` stays degraded with `x509` errors from the load balancer webhooks, the webhooks trust a different CA than the controller's certificate. Copy `ca.crt` from the Secret `aws-load-balancer-tls` into the `caBundle` of every webhook in `aws-load-balancer-webhook` (both the mutating and the validating configuration), then hard-refresh `shop-api`. This happened once on a fresh install and the cause is not known.
