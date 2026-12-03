# Kubernetes in 1 Week — with kind

**Goal:** learn core Kubernetes by running a small microservice stack on a local **kind** cluster.

**Time:** ~3–4 hours/day. **Tools:** Docker, `kind`, `kubectl`, `k9s`, `helm`.

## The practice stack

The 3 apps come from [crud-master-py](https://github.com/01-edu/crud-master-py) (`srcs/`). Everything else uses public images.

| Component       | Image                      | Port | Talks to |
|-----------------|----------------------------|------|----------|
| api-gateway-app | built from `srcs/` Dockerfile | 3000 | inventory-app, RabbitMQ |
| inventory-app   | built from `srcs/` Dockerfile | 8000 | Postgres |
| billing-app     | built from `srcs/` Dockerfile | none (queue consumer only) | RabbitMQ, Postgres |
| Postgres ×2     | `postgres:16-alpine`       | 5432 | — |
| RabbitMQ        | `rabbitmq:3-management`    | 5672 / 15672 | — |

Build the 3 app images once and load them into kind (`kind load docker-image <name>:<tag>`). No registry needed.
- Always use a version tag (`inventory-app:v1`), never `:latest`. With `:latest` Kubernetes tries to pull from Docker Hub and you get ImagePullBackOff.
- Set `PYTHONUNBUFFERED=1` on all 3 apps, or Python buffers its output and `kubectl logs` stays empty.

### Env vars each app reads

| App | Env vars | Hardcoded in code |
|---|---|---|
| inventory-app | `APP_PORT`, `INVENTORY_DB_USER`, `INVENTORY_DB_PASSWORD`, `INVENTORY_DB_NAME` | DB host = `localhost` |
| billing-app | `BILLING_DB_USER`, `BILLING_DB_PASSWORD`, `BILLING_DB_NAME`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `RABBITMQ_QUEUE` | DB host = `localhost` |
| api-gateway-app | `APP_PORT`, `INVENTORY_APP_HOST`, `INVENTORY_APP_PORT`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `RABBITMQ_QUEUE` | nothing |

Values come from the repo's `.env.example`.

**Note:** the apps connect to Postgres at `localhost`. On Days 1–2, run each Postgres as a **second container in the same Pod** as its app (containers in one Pod share `localhost`). At the start of Day 3 you split them into separate Pods. This needs a small code change (see Day 3).

---

## Day 1 — Cluster and Pods (1)
- Create a cluster: `kind create cluster --config` with 1 control plane + 3 workers
- Learn: control plane vs nodes, what a Pod is, `kubectl get/describe/logs/exec/explain`
- Run public images as standalone Pods (`nginx`, `postgres`, `rabbitmq`), exec into them, read logs
  - Run `postgres` once **without** `POSTGRES_PASSWORD`, watch it crash, find the reason in the logs, then fix it
- Write your first Pod YAML by hand and `kubectl apply -f` it
- **Done when:** you can create, inspect and delete Pods without looking up commands

## Day 2 — Deployments, Services, Namespaces (1)
- Create a `crud` namespace
- Deploy RabbitMQ and inventory-app (+ Postgres container) as **Deployments** with **ClusterIP Services**
  - RabbitMQ: set `RABBITMQ_DEFAULT_USER` / `RABBITMQ_DEFAULT_PASS`. The default `guest` user can only connect from localhost, so other Pods get refused
  - Expect inventory-app to restart once or twice at startup: it creates its tables right away and crashes if Postgres isn't ready yet
- Learn: labels/selectors, ReplicaSets, Service DNS (`<svc>.<ns>.svc.cluster.local`), `port-forward`
- Practice: scale up/down, delete Pods and watch them come back, rolling update + `rollout undo`
  - Scale inventory-app to 3, add movies, then `GET` a few times: each replica has its **own** database. This is why the same-Pod Postgres has to go on Day 3
- **Done when:** `curl localhost:8000/api/movies` works through `port-forward`

## Day 3 — Config, Secrets, storage (1)
- **First: split Postgres out**
  - In `inventory-app/app/__init__.py` replace `localhost` with `os.getenv("INVENTORY_DB_HOST")`
  - In `billing-app/server.py` replace `localhost` with `os.getenv("BILL_DB_HOST")`
  - (These names already exist in the repo's Vagrantfile, the code just never read them)
  - Rebuild as `:v2`, load into kind, and give each Postgres its own Pod + Service
- Move env vars into a **ConfigMap** and a **Secret** (passwords)
  - One shared ConfigMap for common keys (queue name, RabbitMQ host/port, inventory host/port)
  - `APP_PORT` set per app (in the Deployment or a ConfigMap for each app): gateway and inventory both read `APP_PORT` but need 3000 and 8000
  - Learn how `envFrom` and `env` combine and which one wins
- Add a **PVC** so Postgres data survives Pod restarts; learn PV/PVC/StorageClass (kind ships one)
- Convert a database to a **StatefulSet** and compare it with a Deployment
- Deploy billing-app and api-gateway-app
- **Done when:** the full flow works: `POST /api/movies` via the gateway, and `POST /api/billing/` orders land in the billing DB
  - Billing body needs `user_id`, `number_of_items`, `total_amount`, e.g. `{"user_id": 1, "number_of_items": 2, "total_amount": 30.5}`. A message with missing fields is never acked and stays in the queue

## Day 4 — Health, resources, debugging (2)
- Add **readiness/liveness probes**
  - inventory-app: HTTP readiness on `GET /api/movies` (also checks the DB), `tcpSocket` liveness on 8000
  - api-gateway-app: `tcpSocket` probes on 3000. Don't use `/api/movies` for liveness: it goes through to inventory, so an inventory outage would restart the gateway too (cascading failure)
  - billing-app: no HTTP port, so use an `exec` probe or no liveness probe, and be able to explain why
  - Postgres/RabbitMQ: TCP probes (or `pg_isready` / `rabbitmq-diagnostics` exec probes)
- Set **requests/limits** on every container
- Break things on purpose: wrong image tag (ImagePullBackOff), bad env var (CrashLoopBackOff), huge CPU request (Pending), tiny memory limit (OOMKilled), stop billing-app and watch the queue fill in the RabbitMQ UI
  - Also: remove `APP_PORT` from inventory-app. The server tries to listen on `*:None` and crashes
- **Done when:** you can diagnose each failure from `describe` + `get events` alone

## Day 5 — Ingress and NetworkPolicies (2)
- Rebuild the kind cluster with everything Day 5 needs, in one go (kind can't change these on a running cluster):
  - `extraPortMappings` for 80/443 on the control-plane node, plus the `ingress-ready=true` node label
  - `networking.disableDefaultCNI: true` and a `podSubnet`, so you can install **Calico** (kind's default CNI doesn't enforce NetworkPolicies)
  - Re-apply your Day 1–4 YAML: a good check that it really captures the whole stack
- Install an ingress controller and expose the gateway via **Ingress** (`localhost/api/...`)
  - Note: **ingress-nginx was retired in March 2026** (no more fixes or security patches). It still installs and is fine for learning the Ingress resource, but the community recommends **Gateway API**
  - Option: learn Ingress with ingress-nginx, then do the same with Gateway API (e.g. Envoy Gateway or Traefik)
- Add **NetworkPolicies**: only the gateway reaches inventory-app; only the apps reach RabbitMQ/Postgres
- **Done when:** the API works with no `port-forward`, and a throwaway Pod can't reach Postgres

## Day 6 — Helm and autoscaling (3-4)
- Use a public chart: install RabbitMQ or Postgres from **Bitnami** and compare it with your own YAML
  - Note: since Aug 2025 Bitnami's free images moved to `bitnamilegacy` (no updates). Override `image.repository` to `bitnamilegacy/...`, or pick another maintained chart
- Package your 3 apps as your own **Helm chart** with `values.yaml` (images, replicas, resources)
- Install **metrics-server**, add an **HPA** on inventory-app, load test with `hey` or a curl loop
  - On kind, metrics-server needs the `--kubelet-insecure-tls` arg
  - HPA needs CPU requests set (done on Day 4)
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
  postgres/     inventory-db.yaml, billing-db.yaml   (day 3)
  inventory/    deployment.yaml, service.yaml
  billing/      deployment.yaml
  gateway/      deployment.yaml, service.yaml, ingress.yaml
  policies/     networkpolicies.yaml
helm/crud/      (day 6)
```

## Resources
- kubernetes.io → **Tasks** section
- kind docs: Ingress and LoadBalancer pages
- Gateway API docs: gateway-api.sigs.k8s.io
- Killercoda for quick extra labs
- Next: CKAD prep
