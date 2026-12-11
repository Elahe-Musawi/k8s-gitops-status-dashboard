# k8s-gitops-status-dashboard

A lightweight service status dashboard running on Kubernetes and deployed with **Argo CD (GitOps)**.
The list of services lives in a **ConfigMap**, so adding a service is a Git commit, not a new image.

```
Git (k8s/base) ──► Argo CD (auto-sync, self-heal) ──► Namespace status-dashboard
                                                        ├─ Deployment (nginx, 2 replicas)
                                                        ├─ ConfigMap  → services.json
                                                        └─ Service
```

## How it works
- `app/index.html` is a static page served by `nginx:1.27-alpine`.
- On start it loads `services.json`, which Kubernetes mounts from the ConfigMap `status-dashboard-config`.
- Every 10 seconds the browser requests each service's `healthUrl`:
  - reachable → **UP**, error or timeout (3 s) → **DOWN**
  - no `healthUrl` (e.g. a database, which does not speak HTTP) → **UNKNOWN**

```json
{ "name": "API Gateway", "url": "api.example.internal", "healthUrl": "https://api.example.internal/healthz" }
```

## Project layout
```
app/
  index.html               dashboard (HTML + vanilla JS)
  Dockerfile               nginx image
k8s/base/
  kustomization.yaml
  namespace.yaml
  configmap.yaml           services.json
  deployment.yaml          2 replicas, resource limits, readiness + liveness probes
  service.yaml
argocd/
  application.yaml         Argo CD Application (auto-sync, prune, self-heal)
```

## Run it

### Local cluster (kind / minikube)
```bash
docker build -t status-dashboard:v2 app/
kind load docker-image status-dashboard:v2      # minikube: minikube image load status-dashboard:v2
kubectl apply -k k8s/base
kubectl -n status-dashboard port-forward svc/status-dashboard 8080:80
# open http://localhost:8080
```

### With Argo CD (GitOps)
```bash
kubectl apply -f argocd/application.yaml
```
Then change `k8s/base/configmap.yaml`, push, and watch Argo CD sync the new service list.
(Pods read the ConfigMap at start: `kubectl -n status-dashboard rollout restart deploy/status-dashboard` to apply it right away.)

## Limitations / next steps
- Checks run in the **browser**, so a `healthUrl` must be reachable from the viewer's machine, and cross-origin URLs only show *reachable / not reachable*. A small backend (e.g. Python or Go) running inside the cluster could check internal services and return real status codes.
- Push the image to a registry (e.g. GHCR) with a GitHub Actions workflow.
- Run as non-root (`nginxinc/nginx-unprivileged`) with `readOnlyRootFilesystem`.
