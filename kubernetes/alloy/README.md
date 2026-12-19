# Alloy

Grafana Alloy running as a DaemonSet in the Kubernetes cluster. Collects pod/container logs from every node and ships them to the existing Loki instance — the same one the Proxmox VMs already log to.

Installed via Helm (`grafana/alloy` chart), not yet migrated to Flux/gitops — see [`runbooks/prometheus-alloy-kubernetes-init.md`](../../runbooks/prometheus-alloy-kubernetes-init.md) for the full plan.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `alloy` |
| Chart | `grafana/alloy` |
| Mode | DaemonSet (one pod per node) |
| Config | `alloy-values.yaml` (`alloy.configMap.content`) |

## Log destination

| Client | Endpoint |
|--------|----------|
| Loki (in-cluster) | `http://loki.loki.svc.cluster.local:3100/loki/api/v1/push` |

## Config files

| File | Description |
|------|-------------|
| `alloy-values.yaml` | Helm values — Alloy config (River syntax) discovering Kubernetes pods and forwarding their logs to Loki |

## Labels and queries

The config promotes `namespace`, `pod`, `container`, `node` and `app` to Loki labels. `app` comes only from `app.kubernetes.io/name`; the gitops apps use the plain `app:` label, so their streams have no `app`. Filter them by `namespace` + `container`:

```
{namespace="bitcoin-core", container="bitcoind"}
{namespace="electrs", container="electrs"}
```

This is the same stream as `kubectl logs` / k9s. Nothing had to change here when bitcoind and electrs moved from the Knots VM into the cluster: the DaemonSet already tails every pod. bitcoind logs to stdout only (`printtoconsole=1`, `nodebuglogfile=1`).

### Optional changes, not applied (2026-12-19)

A values draft from the kubernetes agent has two optional changes. Neither is needed for the dashboards, and neither is confirmed as applied:

1. Also fill `app` from the `app:` pod label.
2. Make each Alloy pod tail only the pods on its own node: `selectors { role = "pod"; field = "spec.nodeName=" + coalesce(sys.env("HOSTNAME"), constants.hostname) }` in `discovery.kubernetes "pods"`. Today all 3 DaemonSet pods tail every container, so every line goes 3x through the API. This needs `HOSTNAME=spec.nodeName` in the DaemonSet env (the 1.17.0 chart sets it). Check with `kubectl -n alloy get ds alloy -o yaml | grep -A3 'name: HOSTNAME'` before a `helm upgrade`, or Alloy finds no pods at all.

Related: with no clustering, `loki.source.kubernetes_events` also collects every event 3 times (once per replica). See the [runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).
