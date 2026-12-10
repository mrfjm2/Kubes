# Progress

Tracks where I am in [LEARNING_PLAN.md](LEARNING_PLAN.md).

Legend: ✅ done · 🔄 in progress · ⬜ not started

## Day 1 — Cluster and Pods ✅

- ✅ **Part 1: Cluster**
  - Created the 4-node kind cluster (1 control plane + 3 workers)
  - Saw what runs on the control plane vs every node
  - Stopped and restarted a node (`NotReady` → taints → `Ready`)
- ✅ **Part 2: Pods**
  - ✅ nginx: `run`, `get`, `describe`, `logs`, `exec`, `port-forward`, `delete`
  - ✅ Postgres: break it on purpose, fix it from the logs, connect with `psql`
  - ✅ RabbitMQ: run it and open its management page
- ✅ **Part 3: YAML**
  - Wrote `practice/pod-db.yaml` and `practice/pod-mq.yaml` by hand and applied them
  - Used `kubectl explain` and `--dry-run` to find and check fields
  - Saw that labels can change on a running Pod but env can't
- ✅ **Day 1 check:** created, inspected and deleted the RabbitMQ Pod from my own YAML
  - To tighten: kubectl command grammar (`<verb> <type> <name>`) and `port-forward LOCAL:REMOTE`

## Day 2 — Deployments, Services, Namespaces

- ✅ **Part 1: Build the app images**
  - Clone crud-master-py, build the 3 images with a `:v1` tag, `kind load` them into the cluster
- ✅ **Part 2: Deployments** (with nginx)
  - Deployment → ReplicaSet → Pods, labels and selectors
  - Self-healing (delete a Pod, watch it come back), scaling up and down
  - Rolling update, `rollout status/history/undo`
- ✅ **Part 3: Namespace + RabbitMQ**
  - Create the `crud` namespace
  - Turn `pod-mq.yaml` into a Deployment + ClusterIP Service
  - Reach it by DNS name from another Pod (`<svc>.<ns>.svc.cluster.local`)
- ✅ **Part 4: inventory-app**
  - Deployment with 2 containers in one Pod (app + Postgres sharing `localhost`) + Service
  - Expect a few restarts at startup
  - `port-forward` and `curl localhost:8000/api/movies`, add movies with `POST`
- ✅ **Part 5: Scale it and break it**
  - Scale inventory-app to 3 and see that each replica has its own database
  - Change an env var, roll it out, then `rollout undo`
- ⬜ **Day 2 check:** `curl localhost:8000/api/movies` works through `port-forward`, all YAML saved under `k8s/`

## Rest of the week
- ⬜ **Day 3: Config and storage.** Split Postgres into its own Pods, add ConfigMap, Secret, PVC and StatefulSet, deploy billing and gateway, test the full flow
- ⬜ **Day 4: Health and debugging.** Add probes and resource limits, break things on purpose and fix them
- ⬜ **Day 5: Ingress and NetworkPolicies.** Rebuild the cluster with ports and Calico, reach the API without `port-forward`
- ⬜ **Day 6: Helm and autoscaling.** Use a public chart, build my own chart, add an HPA
- ⬜ **Day 7: Rebuild and stretch.** Rebuild everything from scratch, then a stretch topic

Reference notes for each part are in [NOTES.md](NOTES.md).
