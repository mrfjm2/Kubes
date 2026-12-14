# Kubernetes Notes

Short reference notes from each part of [LEARNING_PLAN.md](LEARNING_PLAN.md). Progress is tracked in [PROGRESS.md](PROGRESS.md).

---

## Day 1 — Part 1: The cluster

### kind commands
```bash
kind create cluster --config kind-config.yaml   # create the cluster
kind delete cluster --name dev                  # delete it
kubectl config current-context                  # which cluster kubectl talks to (should be kind-dev)
kubectl get nodes -o wide                       # list nodes with IPs
kubectl get pods -n kube-system -o wide         # system Pods and which node they're on
```

### How it's built
```
Cluster (dev)
 └── Nodes        4 Docker containers acting as machines (1 control plane + 3 workers)
      └── Pods    smallest thing Kubernetes runs
           └── Containers   the actual app processes
```
- In kind, each node is a Docker container (`docker ps` shows them)
- `control-plane` and `worker` are fixed roles. Node names come from the cluster name: `dev-control-plane`, `dev-worker`, `dev-worker2`, ...
- `name: dev` in the config → context `kind-dev`

### What each component does
| Component | Runs on | Job |
|---|---|---|
| kube-apiserver | control plane | The only door in. Everything talks to it |
| etcd | control plane | Database holding the cluster state |
| kube-scheduler | control plane | Picks a node for each new Pod |
| kube-controller-manager | control plane | Keeps reality matching what was asked |
| kubelet | every node | Starts and watches containers on its node |
| kube-proxy | every node | Routes Service traffic to Pods |
| kindnet | every node | Pod network between nodes |
| coredns | any node | Cluster DNS (service names → IPs) |

### How Pods get created
- **Static Pod:** file in `/etc/kubernetes/manifests` on the node, run by the kubelet. Name = `<name>-<node>` (e.g. `etcd-dev-control-plane`)
- **DaemonSet:** one Pod on every node, random suffix (e.g. `kube-proxy-7gnpp`). New node → new Pod automatically
- **Deployment:** keeps N replicas running (e.g. `coredns` with 2)

### IPs
- `172.20.0.x` = node IPs (Docker network)
- `10.244.x.x` = Pod IPs (Kubernetes Pod network). Each node gets its own slice
- System Pods with `hostNetwork: true` use the node's IP instead of a Pod IP
- Neither is reachable from the Mac directly → use `port-forward` (or Ingress later)

### Taints
- The control plane has `node-role.kubernetes.io/control-plane:NoSchedule` → my apps never land there
- `NoSchedule` = no new Pods go to this node
- `NoExecute` = Pods already there get evicted (unless they tolerate it)

### When a node dies
- Heartbeats stop → after ~40–50s the node becomes `NotReady`
- It gets `unreachable:NoSchedule` and `unreachable:NoExecute` taints
- Normal Pods are evicted after 300s (5 min) and recreated elsewhere (only if a controller manages them)
- DaemonSet Pods stay and wait for the node to come back
- The scheduler places a Pod once and never moves it later

---

## Day 1 — Part 2: Pods

### Commands
```bash
kubectl run web --image=nginx            # start a single Pod
kubectl get pods                         # list Pods
kubectl get pods -o wide                 # + Pod IP and node
kubectl describe pod web                 # full details + Events (debug here first)
kubectl logs web                         # app output
kubectl logs web -f                      # follow logs live
kubectl exec -it web -- bash             # shell inside the container (-- separates kubectl args from the command)
kubectl port-forward pod/web 8080:80     # localhost:8080 on the Mac → port 80 in the Pod
kubectl delete pod web                   # delete it
```

### Things to remember
- **Healthy Events order:** `Scheduled` → `Pulling` → `Pulled` → `Created` → `Started`. If something breaks, the Events stop at the failing step
- `ContainerCreating` for a long time → usually the image pull. Check `describe`
- `kubectl run` adds a `run=<name>` label automatically. Labels are how Services find Pods (Day 2)
- Pods without a namespace go to `default`
- A plain Pod has nothing watching it. Delete it and it's gone for good → that's why we use Deployments (Day 2)
- `exec` traffic shows in the logs from inside the Pod. `port-forward` traffic shows as `127.0.0.1`

### Crashing Pods (Postgres example)
```bash
kubectl run db --image=postgres:16-alpine --env="POSTGRES_PASSWORD=password"   # env var = docker's -e
kubectl get pods -w                       # -w = watch status changes live
kubectl logs db                           # why it crashed
kubectl logs db --previous                # logs from the run that crashed (if it already restarted)
kubectl exec db -- env | grep POSTGRES    # one-off command, no -it needed
kubectl exec -it db -- sh                 # alpine images have sh, not bash
```
- **The debug pattern:** `get pods` shows *that* something is wrong, `logs` shows *why*, `describe` shows what Kubernetes did
- `Running` → `Error` → restart, again and again → `CrashLoopBackOff` (waits 10s, 20s, 40s ... up to 5 min between tries)
- RESTARTS going up = the app keeps crashing. The kubelet restarts it because the default `restartPolicy` is `Always`
- You can't add env vars to a running Pod. Delete it and create it again
- Repeat `--env` for more than one variable
- Env vars are plain text, visible to anyone who can `exec` or `describe` → passwords go in a Secret (Day 3)
- `postgres:16-alpine` needs `POSTGRES_PASSWORD` or it exits on startup
- Data written inside a container is lost when the Pod is deleted, and even when the container crashes and restarts → volumes / PVC (Day 3)

### RabbitMQ
```bash
kubectl run mq --image=rabbitmq:3-management \
  --env=RABBITMQ_DEFAULT_USER=rabbit --env=RABBITMQ_DEFAULT_PASS=password
kubectl logs mq | grep -iE "created user|listener started|startup complete"   # find the key lines fast
kubectl logs mq --tail=20                 # only the last 20 lines
kubectl port-forward pod/mq 15672         # one number = same port on both sides
kubectl delete pod mq db                  # delete several Pods at once
```
- Ports: `5672` = AMQP (apps send/receive messages), `15672` = management web UI
- "Running" doesn't mean the app is ready. RabbitMQ took ~6s after start → readiness probes fix this (Day 4)
- `Created user 'rabbit'` in the logs = the env vars worked
- Default `guest` user only works from localhost, so the apps need a real user

---

## Day 1 — Part 3: YAML

### Every object has 4 top-level fields
```yaml
apiVersion: v1        # kubectl explain pod → VERSION line (Deployments: apps/v1)
kind: Pod
metadata:             # name, labels, namespace
  name: db
  labels:
    app: db
spec:                 # what you want to run
  containers:         # list → items start with "-"
    - name: postgres
      image: postgres:16-alpine
      env:
        - name: POSTGRES_PASSWORD
          value: "password"     # env values are strings, quote them when unsure
      ports:
        - containerPort: 5432   # mostly documentation
```
Example file: `practice/pod-db.yaml`

### Commands
```bash
kubectl explain pod                        # built-in docs for any field
kubectl explain pod.spec.containers.env    # drill down; <[]Type> means a list
kubectl apply -f practice/pod-db.yaml      # create (or update) from a file
kubectl delete -f practice/pod-db.yaml     # delete whatever the file describes
kubectl get pods --show-labels
kubectl run db --image=postgres:16-alpine --env="POSTGRES_PASSWORD=password" \
  --port=5432 --dry-run=client -o yaml     # print a YAML draft, create nothing
kubectl run ... --dry-run=client -o yaml > file.yaml   # save the draft to a file
```

### Things to remember
- Indentation = structure. 2 spaces, never tabs
- `- name:` under `containers:` can be indented or not. Both are valid YAML (`--dry-run` doesn't indent)
- Field order doesn't matter
- `kubectl exec db -- psql ...` needs the space after `--`
- Defaults Kubernetes fills in: `restartPolicy: Always`, `dnsPolicy: ClusterFirst`, `resources: {}`
- `status:` is written by the cluster, never by you
- `kubectl run` uses the label `run=<name>`. In your own files, use `app: <name>`

### Updating with apply
```bash
kubectl apply -f practice/pod-db.yaml              # first time: "created", later: "configured"
kubectl replace --force -f practice/pod-db.yaml    # delete + recreate in one command (needs -f)
```
- `metadata` (labels) can be changed on a running Pod → `configured`
- Most of a Pod's `spec` (env, ports, ...) is locked once it exists → `Forbidden` error with a diff of what you tried to change
- Only the image, a few timeouts and new tolerations can change in place
- To change anything else: delete and recreate → this is why real apps use Deployments, which roll out new Pods for you (Day 2)

### kubectl grammar (the Day 1 check lesson)
```
kubectl <verb> <type> <name>      kubectl get pod mq / kubectl delete pod mq
kubectl <verb> <type>/<name>      kubectl delete pod/mq
kubectl <verb> -f <file>          kubectl delete -f practice/pod-mq.yaml
kubectl <verb> <pod-name>         logs, exec, port-forward assume a Pod
```
- `get` / `describe` / `delete` need a **type** (pod, node, ...). `kubectl delete mq` fails, `kubectl delete pod mq` works
- `logs` is a verb, not a type → `kubectl logs mq`, never `kubectl get logs`
- `kubectl --help` lists all verbs. `kubectl <verb> --help` shows examples for one verb
- `kubectl api-resources` lists every type the cluster knows

### port-forward = LOCAL:REMOTE
```bash
kubectl port-forward pod/mq 15672          # same port both sides
kubectl port-forward pod/mq 8083:15672     # localhost:8083 on the Mac → 15672 in the Pod
```
- The REMOTE port must be one the app actually listens on. `port-forward pod/mq 8083` means 8083 → 8083 inside the Pod → nothing there → `connection refused`

### Validating before applying
```bash
kubectl apply --dry-run=server -f file.yaml   # API server checks it, creates nothing
```
- Typos like `-env:` show up as `strict decoding error: unknown field "spec.containers[0].-env"`

---

## Day 2 — Part 1: App images

```bash
cp -r /tmp/crud-master-py/srcs apps                     # app code lives in my repo under apps/
docker build -t inventory-app:v1 apps/inventory-app      # -t name:tag, path = folder with the Dockerfile
docker build -t billing-app:v1 apps/billing-app
docker build -t api-gateway-app:v1 apps/api-gateway-app
kind load docker-image inventory-app:v1 billing-app:v1 api-gateway-app:v1 --name dev
docker exec dev-worker crictl images | grep -E "inventory|billing|gateway"   # check inside a node
```
- kind nodes have their own image store (containerd). They can't see Docker's images on the Mac → `kind load` copies them into **every** node
- No registry needed. Each time I rebuild, I need a new tag (`v2`) and another `kind load`
- `crictl` = container tool inside the node, like `docker images` for containerd
- `inventory-app:v1` becomes `docker.io/library/inventory-app:v1` (the default prefix for short names)
- Always use a version tag, never `latest`

---

## Day 2 — Part 2: Deployments

### Template
```yaml
apiVersion: apps/v1          # not v1! (kubectl api-resources | grep -i deployment)
kind: Deployment             # kind is case-sensitive, always capitalized
metadata:
  name: web                  # Deployment name, can be anything
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web               # ┐ these two must match
  template:                  # │ (template can have extra labels)
    metadata:                # │
      labels:                # │
        app: web             # ┘
    spec:                    # = a normal Pod spec
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```
Example file: `practice/deploy-web.yaml`

### Commands
```bash
kubectl get deployments / replicasets / pods --show-labels
kubectl scale deployment web --replicas=5       # quick, but the file wins on next apply
kubectl rollout status deployment web           # watch an update finish
kubectl rollout history deployment web          # list revisions
kubectl rollout undo deployment web             # go back one revision
kubectl rollout undo deployment web --to-revision=1
```

### How it works
- Deployment → ReplicaSet → Pods. Names: `web` → `web-59b455d4bd` → `web-59b455d4bd-k4wr7`
- The controller counts Pods **by label**, not by name. Delete a Pod → it makes a new one (self-healing)
- `pod-template-hash` label is added automatically = fingerprint of the template. New template → new hash → new ReplicaSet
- `READY` = running and ready, `UP-TO-DATE` = running the newest template, `AVAILABLE` = able to serve

### Rolling update
- Change the template (e.g. image) + `apply` → new ReplicaSet scales up, old one scales down, one Pod at a time
- The old ReplicaSet stays at 0 replicas → that's what `rollout undo` uses
- **Bad image** → the new Pod gets `ErrImagePull` / `ImagePullBackOff`, the rollout stops, and the old Pods keep serving (`READY 3/3`, `UP-TO-DATE 1`). No downtime
- Only changes to `template` create a new revision. Changing `replicas` doesn't

### The file is the source of truth
- `kubectl scale` or `rollout undo` change the cluster but not the file → the next `apply` puts the file's values back
- After an undo, fix the file too (in real teams: revert the commit in git), or the next `apply` brings the bad version back

### rollout commands
| Command | Use |
|---|---|
| `rollout status` | Wait and watch until an update finishes (or see it's stuck). CI/CD uses it to block until a deploy is done |
| `rollout history` | List revisions. `--revision=2` shows what that revision contained |
| `rollout undo` | Go back one revision. `--to-revision=N` jumps to a specific one |
| `rollout restart` | Recreate all Pods one by one with the same image (e.g. after a ConfigMap change) |
| `rollout pause` / `resume` | Stop a rollout halfway and continue later |
- Add `kubernetes.io/change-cause: "why"` under the Deployment's `metadata.annotations` → shows in `history` instead of `<none>`

---

## Day 2 — Part 3: Namespace + Service

### Namespace
```yaml
apiVersion: v1
kind: Namespace          # capital N
metadata:
  name: crud
```
- A folder inside the cluster. Everything for the stack goes in `crud`
- Add `namespace: crud` to each object's `metadata` (Deployment, Service). Pods land in their Deployment's namespace
- Every command needs `-n crud` now (`kubectl get all -n crud`)

### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mq                 # = the DNS name
  namespace: crud
spec:
  type: ClusterIP          # inside the cluster only (default)
  selector:
    app: mq                # send traffic to Pods with this label
  ports:
    - name: amqp
      port: 5672           # what clients connect to
      targetPort: amqp     # where it goes on the Pod (by name or number)
```
Example file: `k8s/rabbitmq/rabbitmq.yaml` (Deployment + Service, separated by `---`)

- Pod IPs change when Pods are recreated. A Service gives a **fixed IP and name** in front of them
- `containerPort` = what the app listens on, `targetPort` = where the Service sends traffic, `port` = what clients use
- `port` can be anything (clients must use it). `targetPort` must be a port the app really listens on
- Only 1 RabbitMQ replica: each Pod would be a separate broker with separate queues

### IP ranges
| Range | What | See it with |
|---|---|---|
| `172.20.0.x` | Nodes | `kubectl get nodes -o wide` |
| `10.244.x.x` | Pods | `kubectl get pods -o wide` |
| `10.96.x.x` | Services (fixed) | `kubectl get svc -n crud` |

### Checking a Service
```bash
kubectl get endpoints mq -n crud        # which Pod IPs it sends to (old API, still works)
kubectl get endpointslices -n crud      # newer API, same info
kubectl port-forward -n crud svc/mq 15672   # no need to know the Pod name
```
- **Empty endpoints = the selector matches no Pod** (most common Service mistake)
- `port-forward svc/...` picks one Pod and connects to it directly

### DNS
| From | Name that works |
|---|---|
| Same namespace (`crud`) | `mq` |
| Another namespace | `mq.crud` or `mq.crud.svc.cluster.local` |
- CoreDNS answers at `10.96.0.10` (the `kube-dns` Service)
- The `NXDOMAIN` lines in `nslookup` are noise: it tries each search domain and prints the misses. One `Name:` / `Address:` hit is what counts
- busybox `nslookup` doesn't always expand short names with a dot (`mq.crud`). Test with `wget` or the full name instead

### Throwaway debug Pod
```bash
kubectl run tmp -n crud --rm -it --image=busybox:1.36 -- sh   # --rm = deleted on exit
nslookup mq
wget -qO- http://mq:15672 | head -5
```

---

## Day 2 — Part 4: inventory-app (2 containers in 1 Pod)

Files: `k8s/inventory/deployment.yaml`, `k8s/inventory/service.yaml`

```yaml
      containers:                     # a list → several containers in one Pod
        - name: inventory-app
          image: inventory-app:v1     # my own image, loaded with kind load
          env:
            - name: APP_PORT
              value: "8000"           # env values must be strings → quote numbers
            ...
        - name: postgres
          image: postgres:16-alpine
          env:
            - name: POSTGRES_USER     # read by the postgres image itself
              value: "user01"
            ...
```
- Containers in one Pod **share the network** → the app reaches Postgres at `localhost:5432`
- Postgres *creates* `user01` / `inventory_db` at first start, the app *logs in* with the same values → they must match
- The Service only exposes 8000. Postgres isn't reachable from outside the Pod
- Where env vars come from: `grep -rn getenv apps/<app>` for the names, `.env.example` for the values, image docs for `POSTGRES_*`

### Commands
```bash
kubectl apply -f k8s/inventory/                              # apply every file in a folder
kubectl logs -n crud deploy/inventory -c inventory-app       # -c = which container
kubectl logs -n crud deploy/inventory -c inventory-app --previous   # the run that crashed
kubectl exec -n crud deploy/inventory -c postgres -- psql -U user01 -d inventory_db -c "SELECT * FROM movies;"
kubectl port-forward -n crud svc/inventory 8000
curl localhost:8000/api/movies
curl -X POST -H "Content-Type: application/json" -d '{"title": "Inception", "description": "dreams"}' localhost:8000/api/movies
curl localhost:8000/api/movies/1
```

### Startup restarts
- `READY 1/2` = one of the two containers is up
- The app starts faster than Postgres → can't connect → crashes → restarts → CrashLoopBackOff → eventually `2/2`
- Postgres is slow on first start: it runs a temporary server to create the user/DB, stops it, then starts for real
- Fixed properly on Day 4 (probes) and Day 3 (separate DB Pod)

---

## Day 2 — Part 5: Scale it and break it

### Scaling a Pod that holds its own database
- 3 replicas = 3 Pods = **3 separate Postgres databases**
- The Service spreads requests randomly across Pods → the same `GET` returns different data each time
- A movie added through `port-forward` only lands in **one** Pod's DB → shows up in about 1 out of 3 answers
- Every rollout / restart / crash replaces the Pod → its database starts empty → data lost
- → Day 3: Postgres in its own Pod + a PVC

### A broken app that Kubernetes thinks is fine
- `APP_PORT=9000` → app listens on 9000, Service sends to 8000 → `Empty reply` / `Connection refused`
- But the process is alive → Pod `2/2 Running` → `rollout status` says **successfully rolled out** → old working Pod deleted → outage
- Compare: `nginx:9.99` never started → rollout stopped by itself → no downtime
- Without probes, Kubernetes only checks "is the process alive?", not "does the app answer?"
- → Day 4: a readiness probe on `:8000` would have stopped this rollout

### Mistakes I made (and what they taught)
- `rollout undo` fixed the cluster but not the file → the next `apply` (to scale) rolled the broken version out again. **Always fix the file after an undo**
- `port-forward` is tied to one Pod. After a rollout it dies (`lost connection to pod`) → wait for `rollout status`, then start a new one
- `port-forward` holds the terminal → run `curl` in a second terminal (Cmd+T)
- Port already in use → `lsof -i :8000`, then `kill <PID>`. Or use another local port (`8001:8000`)
- `undo` reuses the old ReplicaSet (same hash), it doesn't build a new one

---

## Day 3 — Part 1: Code change + v2 images

### The change
```python
# apps/inventory-app/app/__init__.py
f'@{os.getenv("INVENTORY_DB_HOST", "localhost")}:5432/{os.getenv("INVENTORY_DB_NAME")}'
# apps/billing-app/server.py
f'@{os.getenv("BILL_DB_HOST", "localhost")}:5432/{BILLING_DB_NAME}'
```
- Connection string: `postgresql://user:password@HOST:5432/database`
- Before: user, password, database came from env vars, but the host was typed as `localhost`
- `localhost` = the same Pod → only works while Postgres is a container in the app's Pod
- Now the host comes from an env var → set it to a Service name (`inventory-db`) in the Deployment
- `os.getenv("X", "localhost")` → value of `X`, or `"localhost"` **if X isn't set**. It's a default, not a backup DB: if the host is set but down, the app crashes (it doesn't try localhost)
- f-string: `f'...{expr}...'` puts the value of `expr` into the text. Strings on separate lines inside `( )` are joined
- Rule: anything that changes between environments (hosts, ports, passwords) comes from env vars, not code

### Build + load
```bash
docker build -t inventory-app:v2 apps/inventory-app
docker build -t billing-app:v2 apps/billing-app
kind load docker-image inventory-app:v2 billing-app:v2 --name dev
docker exec dev-worker crictl images | grep -E "inventory|billing"   # v1 and v2 both there
```
- New code → new tag. Never overwrite a tag that nodes already have
- Rebuild was ~3s: Docker reused the cached layers (`CACHED`) and only re-ran `COPY . .`, because only the code changed. `requirements.txt` didn't → pip install was skipped
- `docker exec dev-worker crictl images` = list images **inside the node** (containerd). Proves `kind load` worked

---

## Day 3 — Part 2: Postgres in its own Pod

Files: `k8s/postgres/inventory-db.yaml` (Deployment + Service), `k8s/inventory/deployment.yaml` (v2, one container)

```
inventory Pod 1 ┐
inventory Pod 2 ┼──▶ Service "inventory-db":5432 ──▶ inventory-db Pod (postgres)
inventory Pod 3 ┘
```
- inventory-app:v2 + env `INVENTORY_DB_HOST: "inventory-db"` → connects to the Service by name instead of `localhost`
- The inventory Pod has one container again → `1/1` instead of `2/2`
- `postgres:16-alpine` is the official image from Docker Hub, pulled automatically. I only build my own apps
- Service `selector` picks **Pods** by label. `name` = DNS name. `port` = what clients use, `targetPort` = the container port (by name)
- Result: 3 app replicas, **1** database → the same data from every Pod (8/8, vs 3/8 on Day 2). New Pods see data that was added before they existed
- DB started first → app Pods start with 0 restarts

### Lessons from mistakes
- Folder typo (`postegres`) → `apply` found no file → no DB Pod → app crashed. If a Pod can't reach something, check that the thing exists: `kubectl get pods -n crud`
- **CrashLoopBackOff waits longer after each crash** (10s, 20s, 40s ... 5 min). When the cause is fixed, skip the wait: `kubectl rollout restart deployment <name> -n crud` (or delete the Pod)
- `rollout restart` adds a timestamp to the template → new ReplicaSet hash → Pods replaced one by one
- A scaling test with `replicas: 1` proves nothing. Check `kubectl get pods` first

### Still missing
- `inventory-db` keeps data in the container → a restart of that Pod loses everything → PVC (Part 4)
- Passwords are plain env vars → Secret (Part 3)

---

## Day 3 — Part 3: ConfigMap + Secret

Files: `k8s/config/configmap.yaml` (`crud-config`), `k8s/config/secret.yaml` (`crud-secrets`)

| Object | For |
|---|---|
| ConfigMap | Normal settings: hosts, ports, DB names, queue name |
| Secret | Users, passwords |
- One place for each value instead of copies in every Deployment

### Secret file
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: crud-secrets
  namespace: crud
type: Opaque          # generic key/value (other types: kubernetes.io/tls, kubernetes.io/dockerconfigjson)
stringData:           # plain text in → Kubernetes stores it base64-encoded under data:
  RABBITMQ_PASSWORD: "password"
```
- `data:` = I base64-encode values myself. `stringData:` = plain text, encoded for me. Reading back always shows `data:`

### Using them in a container
```yaml
          envFrom:                       # Way 1: every key, same names
            - configMapRef:
                name: crud-config
            - secretRef:
                name: crud-secrets
          env:                           # Way 2: one key, can rename
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:            # (configMapKeyRef for a ConfigMap)
                  name: crud-secrets
                  key: INVENTORY_DB_PASSWORD
            - name: APP_PORT             # per-app value
              value: "8000"
```
- `envFrom` = quick, but the container gets **all** keys (inventory also sees billing's password)
- `valueFrom` = precise, and the only way to rename (Postgres/RabbitMQ images expect their own names)
- Same name in both → **`env` wins** over `envFrom` → shared defaults + per-app overrides
- ConfigMap/Secret must exist **before** the Pods → otherwise `CreateContainerConfigError`
- Changing a ConfigMap/Secret does **not** update env vars in running Pods → `kubectl rollout restart deployment <name> -n crud`

### Checking
```bash
kubectl exec -n crud deploy/inventory -- env | grep -E "DB_|RABBIT" | sort
kubectl describe pod -n crud -l app=inventory-db | grep -A4 Environment     # shows the source, not the value
kubectl get secret crud-secrets -n crud -o jsonpath='{.data.RABBITMQ_PASSWORD}' | base64 -d
```
- **base64 is encoding, not encryption.** Anyone allowed to `get secret` can read every password → limit who can read Secrets with RBAC (Day 7 stretch). Real clusters also encrypt Secrets in etcd
- The `%` after decoded output = zsh showing "no newline at the end", not part of the value

### Surprise: Service env vars
- Kubernetes adds env vars for every Service in the namespace that existed when the Pod started: `INVENTORY_DB_SERVICE_HOST`, `INVENTORY_DB_PORT=tcp://10.96.x.x:5432`, ...
- Old Docker-links style. Gotcha: an app reading `<SERVICE>_PORT` expecting a number would get `tcp://...`
- Turn off with `enableServiceLinks: false` in the Pod spec. Use DNS names instead (what this stack does)

