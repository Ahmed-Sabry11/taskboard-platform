# Deployment (Kubernetes and GitOps)

Everything that runs inside a cluster is defined here. On AWS, ArgoCD watches this directory and makes the cluster match it.

## Layout

```
deploy/
├── apps/taskboard/
│   ├── base/                Manifests shared by all environments
│   └── overlays/
│       ├── local/           kind: in-cluster PostgreSQL, NodePort access
│       └── aws/             EKS: ECR images, in-cluster PostgreSQL on EBS, ALB Ingress
├── argocd/
│   ├── install/             ArgoCD itself, pinned version
│   ├── root/                Root application per environment, applied once by hand
│   └── apps/local, apps/aws Applications and projects that the root application creates
├── platform/                Cluster add-ons that are not charts (EBS storage class)
├── monitoring/
│   ├── stack/               Settings for the Prometheus and Grafana chart
│   └── taskboard/           What to scrape, alert rules, and the dashboard for TaskBoard
└── local/                   kind cluster definition and a debug pod
```

| Path | State |
|---|---|
| `apps/taskboard/base`, `overlays/local`, `local` | In use. See [docs/kubernetes-local.md](../docs/kubernetes-local.md). |
| `argocd` | In use on both clusters. See [docs/gitops-local.md](../docs/gitops-local.md) and [docs/gitops-aws.md](../docs/gitops-aws.md). |
| `monitoring` | In use on both clusters. See [docs/observability.md](../docs/observability.md). |
| `overlays/aws`, `platform` | Used on EKS during the AWS sessions. See [docs/gitops-aws.md](../docs/gitops-aws.md). |

## Rules

- **Git is the source of truth.** On AWS nobody runs `kubectl apply`. A change is deployed by merging it to `main`.
- **The base never names an environment.** Anything that differs between local and AWS belongs in an overlay.
- **No Secret manifests.** On both clusters the Secrets are created once with `kubectl`, from the git-ignored `secrets.env`. Git holds references only.
- **Image tags in `overlays/aws` are Git commits.** `scripts/push-images.ps1` builds and pushes the images, and the new tag is merged through a pull request like any other change.
- **Pin versions.** Third-party charts are referenced by exact version.

Render an overlay to see exactly what would be applied:

```powershell
kubectl kustomize deploy/apps/taskboard/overlays/local
```
