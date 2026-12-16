# lab-gitops

GitOps config for a small single-node k3s lab. Argo CD watches this repo and applies everything under `apps/`.
The repo is public and generic: it holds no secrets, addresses, or private hostnames.

## Layout

- `bootstrap/`: one-time install files (Argo CD values, the `root` Application).
- `apps/`: one Argo `Application` per file; `root` picks up anything added here.

## Bootstrap

Argo CD chart `argo/argo-cd` pinned at `10.20.12`.

```sh
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace \
  -f bootstrap/argocd-values.yaml --version 10.20.12
kubectl apply -f bootstrap/root-app.yaml
```

After that, `apps/argocd.yaml` makes Argo manage its own Helm release from the same values file.

## UI

No ingress. Use a port-forward and open https://localhost:8080:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```
