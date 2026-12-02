# Kubernetes in 1 Week — with kind

**Goal:** learn core Kubernetes by running a small microservice stack on a local **kind** cluster.

**Time:** ~3–4 hours/day. **Tools:** Docker, `kind`, `kubectl`, `k9s`, `helm`.

## The practice stack

The 3 apps come from [crud-master-py](https://github.com/01-edu/crud-master-py) (`srcs/`). Everything else uses public images.

| Component       | Image                      | Port | Talks to |
|-----------------|----------------------------|------|----------|
| api-gateway-app | built from `srcs/` Dockerfile | 3000 | inventory-app, RabbitMQ |
| inventory-app   | built from `srcs/` Dockerfile | 8000 | Postgres |
| billing-app     | built from `srcs/` Dockerfile | —    | RabbitMQ, Postgres |
| Postgres ×2     | `postgres:16-alpine`       | 5432 | — |
| RabbitMQ        | `rabbitmq:3-management`    | 5672 / 15672 | — |

Build the 3 app images once and load them into kind (`kind load docker-image <name>`). No registry needed.

**Note:** the apps connect to Postgres at `localhost`. Without touching the code, run each Postgres as a **second container in the same Pod** as its app (containers in one Pod share `localhost`). Later, as an exercise, split them into separate Pods by changing the host to an env var.

---

## Day 1 — Cluster and Pods (1)
- Create a cluster: `kind create cluster --config` with 1 control plane + 2 workers
- Learn: control plane vs nodes, what a Pod is, `kubectl get/describe/logs/exec/explain`
- Run public images as standalone Pods (`nginx`, `postgres`, `rabbitmq`), exec into them, read logs
- Write your first Pod YAML by hand and `kubectl apply -f` it
- **Done when:** you can create, inspect and delete Pods without looking up commands

## Day 2 — Deployments, Services, Namespaces (1)
- Create a `crud` namespace
- Deploy RabbitMQ and inventory-app (+ Postgres container) as **Deployments** with **ClusterIP Services**
- Learn: labels/selectors, ReplicaSets, Service DNS (`<svc>.<ns>.svc.cluster.local`), `port-forward`
- Practice: scale up/down, delete Pods and watch them come back, rolling update + `rollout undo`
- **Done when:** `curl localhost:8000/api/movies` works through `port-forward`

## Day 3 — Config, Secrets, storage (1)
- Move env vars into a **ConfigMap** (ports, hosts, queue name) and a **Secret** (passwords)
- Add a **PVC** so Postgres data survives Pod restarts; learn PV/PVC/StorageClass (kind ships one)
- Convert a database to a **StatefulSet** and compare it with a Deployment
- Deploy billing-app and api-gateway-app
- **Done when:** the full flow works: `POST /api/movies` via the gateway, and `POST /api/billing/` orders land in the billing DB

## Day 4 — Health, resources, debugging (2)
- Add **readiness/liveness probes** (HTTP for Flask apps, TCP for Postgres/RabbitMQ)
- Set **requests/limits** on every container
- Break things on purpose: wrong image tag (ImagePullBackOff), bad env var (CrashLoopBackOff), huge CPU request (Pending), tiny memory limit (OOMKilled), stop billing-app and watch the queue fill in the RabbitMQ UI
- **Done when:** you can diagnose each failure from `describe` + `get events` alone

## Day 5 — Ingress and NetworkPolicies (2)
- Create kind with port mappings 80/443, install **ingress-nginx**
- Expose the gateway via **Ingress** (`localhost/api/...`)
- Add **NetworkPolicies**: only the gateway reaches inventory-app; only the apps reach RabbitMQ/Postgres
  - Note: kind's default CNI doesn't enforce policies; install **Calico** to see them work
- **Done when:** the API works with no `port-forward`, and a throwaway Pod can't reach Postgres

## Day 6 — Helm and autoscaling (3-4)
- Use a public chart: install RabbitMQ or Postgres from **Bitnami** and compare it with your own YAML
- Package your 3 apps as your own **Helm chart** with `values.yaml` (images, replicas, resources)
- Install **metrics-server**, add an **HPA** on inventory-app, load test with `hey` or a curl loop
- **Done when:** `helm install` / `helm uninstall` brings the stack up/down in one command

## Day 7 — Rebuild and stretch (3-4-5)
- Delete the cluster, rebuild everything from your YAML/chart without notes, and write down where you got stuck
- Pick one stretch topic:
  - **RBAC:** a ServiceAccount that can only read Pods in `crud`
  - **GitOps:** Argo CD syncing from your repo
  - **Observability:** kube-prometheus-stack + Grafana dashboards

---

## Suggested layout
```
kind-config.yaml
k8s/
  namespace.yaml
  config/       configmap.yaml, secret.yaml
  rabbitmq/     rabbitmq.yaml
  inventory/    deployment.yaml, service.yaml
  billing/      deployment.yaml
  gateway/      deployment.yaml, service.yaml, ingress.yaml
  policies/     networkpolicies.yaml
helm/crud/      (day 6)
```

## Resources
- kubernetes.io → **Tasks** section
- kind docs: Ingress and LoadBalancer pages
- Killercoda for quick extra labs
- Next: CKAD prep
