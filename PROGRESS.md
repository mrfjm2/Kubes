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

## Rest of the week

- ⬜ **Day 2: Deployments, Services, Namespaces.** Run RabbitMQ and inventory-app, then scale, self-heal and do a rolling update
- ⬜ **Day 3: Config and storage.** Split Postgres into its own Pods, add ConfigMap, Secret, PVC and StatefulSet, deploy billing and gateway, test the full flow
- ⬜ **Day 4: Health and debugging.** Add probes and resource limits, break things on purpose and fix them
- ⬜ **Day 5: Ingress and NetworkPolicies.** Rebuild the cluster with ports and Calico, reach the API without `port-forward`
- ⬜ **Day 6: Helm and autoscaling.** Use a public chart, build my own chart, add an HPA
- ⬜ **Day 7: Rebuild and stretch.** Rebuild everything from scratch, then a stretch topic

Reference notes for each part are in [NOTES.md](NOTES.md).
