# GitOps Configuration Repository

Kustomize and ArgoCD configuration for the GitOps demo application.

## Layout

- `base/` — shared Deployment and Service
- `overlays/staging/` — one replica, automatically synchronized
- `overlays/production/` — two replicas, manually synchronized
- `argocd/` — ArgoCD Applications
- `namespaces.yaml` — target namespaces

## One-time configuration

Replace `REPLACE_OWNER` with the GitHub Container Registry owner and `REPLACE_ORG` with the GitHub owner/repository path. The application repository updates the staging tag automatically. The manual promotion workflow updates the production tag after staging verification.

Apply the resources after installing ArgoCD:

```sh
kubectl apply -f namespaces.yaml
kubectl apply -f argocd/staging.yaml
kubectl apply -f argocd/production.yaml
```

Staging has automated sync, pruning, and self-healing. Production has no automated sync and requires an explicit ArgoCD sync.

## Verification

```sh
kubectl -n gitops-staging rollout status deployment/gitops-demo
kubectl -n gitops-production rollout status deployment/gitops-demo
kubectl -n gitops-staging scale deployment/gitops-demo --replicas=5
```

The staging replica count should be restored by ArgoCD self-healing. Rollback by reverting the image-tag commit, then explicitly syncing production if required.
