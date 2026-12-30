# NGINX Instance Manager (NIM) on ArgoCD — demo

Deploys F5 NGINX Instance Manager (`nginx-stable/nim` chart 2.5.2 / app 2.25.2) on a
throwaway k3d cluster, fully GitOps-managed by ArgoCD, with the admin password hash
kept out of git.

```
argocd/
├── bootstrap/argocd-values.yaml   # argo-cd chart values (out-of-band ArgoCD install)
├── apps/nim.yaml                  # ArgoCD Application -> kustomize overlay (this repo)
├── overlays/nim/kustomization.yaml# kustomize helmCharts inflation of nginx-stable/nim
│                                  #   + patch that DELETES the chart's Secret/nms-auth
└── values/nim-values.yaml         # NIM Helm values (mode, images, NodePort) — no secrets
```

## How the admin password is set (and why it is not in git)

The NIM chart needs an `adminPasswordHash` value (a `crypt(3)` sha512 string from
`openssl passwd -6`) and **refuses to render without one**. It renders that value into
`Secret/nms-auth` (`auth: admin:<hash>`), which the pods mount as `.htpasswd`.

Because a secret must not live in the repo:

1. The kustomize overlay renders the chart with a throwaway placeholder
   (`valuesInline.adminPasswordHash: "!out-of-band"`) and then deletes the rendered
   `Secret/nms-auth` with a `$patch: delete` patch — the placeholder never reaches the cluster.
2. The real `Secret/nms-auth` is created **out of band** and never appears in git:

```bash
kubectl -n nim create secret generic nms-auth \
  --from-literal="auth=admin:$(/opt/homebrew/bin/openssl passwd -6 '<PASSWORD>')"
```

OpenSSL 3 (`/opt/homebrew/bin/openssl`) produces `$6$...`; macOS system LibreSSL has no
`-6` (the chart comment suggests `passwd -1` for LibreSSL). NIM stores only the hash —
if you lose the password it cannot be recovered or reset, only overwritten.

> Production alternatives: SOPS/age or External Secrets Operator managed through ArgoCD.
> This demo keeps the Secret out-of-band because ArgoCD has no native decryption.

## Pull secret (not in git)

NIM images come from `private-registry.nginx.com` and are `linux/amd64` only. The
NGINX subscription JWT is used as the docker username:

```bash
kubectl create namespace nim
kubectl create secret docker-registry regcred -n nim \
  --docker-server=private-registry.nginx.com \
  --docker-username="$(cat license.jwt)" \
  --docker-password=none
```

## Bring it up

```bash
# 1) ArgoCD (out of band)
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update argo
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace \
  --version 10.20.12 -f argocd/bootstrap/argocd-values.yaml --wait --timeout 8m
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d

# 2) The Application (kustomize inflates the chart + drops Secret/nms-auth)
kubectl apply -f argocd/apps/nim.yaml
kubectl -n argocd get app nim

# 3) UI: NodePort 30443 -> https://localhost:30443/ui/ (self-signed)
#    or: kubectl -n nim port-forward svc/apigw 8443:443
curl -sk -u 'admin:<PASSWORD>' -o /dev/null -w '%{http_code}\n' \
  https://localhost:30443/api/platform/v1/systems    # 200 = login OK, 401 = bad password
```

Local dry run of the overlay needs the same flags ArgoCD's repo-server uses
(`kustomize.buildOptions` in `argocd-values.yaml`):

```bash
kustomize build --enable-helm --load-restrictor LoadRestrictionsNone argocd/overlays/nim
```

## Teardown

```bash
k3d cluster delete nim
```
