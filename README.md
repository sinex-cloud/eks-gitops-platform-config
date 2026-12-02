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

Environments: `local` (kind) and `eks` (Amazon EKS).
