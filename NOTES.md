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
