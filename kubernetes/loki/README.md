# Loki

Centralized log aggregation for all VMs and Kubernetes workloads. Manifests are managed in the [gitops](https://github.com/HenriqueTaube/gitops) repo under `platform/loki`.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `loki` |
| Image | `grafana/loki:3.7.0` |
| Mode | Single binary |
| Storage | Longhorn RWX PVC (20Gi) |
| Config | Kubernetes ConfigMap (`loki-config`) |

## Access

| Client | Endpoint |
|--------|----------|
| Grafana (in-cluster) | `http://loki.loki.svc.cluster.local:3100` |
| Alloy on VMs (external) | `http://192.168.1.192:3100` |

External access uses a LoadBalancer service via MetalLB at `192.168.1.192`.

## Log sources

| Source | Where | Shipper | Labels | Status |
|--------|-------|---------|--------|--------|
| Nextcloud + Apache + borg + syslog + auth.log | Nextcloud VM `192.168.1.224` | Alloy (apt), `loki.source.file` | `job`, `host="nextcloud"`, `app` | Alloy configured |
| Pi-hole: `auth.log` only | Pi-hole VM `192.168.1.233` | Alloy (apt), `loki.source.file` | `job="authlog"`, `host="pihole"`, `app="ssh"` | Alloy configured (2026-12-19) |
| All pods (incl. `bitcoind`, `electrs`) | Kubernetes cluster | Alloy DaemonSet, `loki.source.kubernetes` (same stream as `kubectl logs`) | `namespace`, `pod`, `container`, `node`, `app` | Configured |
| Kubernetes events | Kubernetes cluster | Alloy DaemonSet, `loki.source.kubernetes_events` | `job="kubernetes-events"` | Configured |
| ~~Bitcoin Knots + Electrs + syslog~~ | knots VM `192.168.1.151` | Alloy (apt) | `job` = `bitcoind`/`electrs`/`syslog_knots`/`authlog`, `host="knots"` | **Gone:** VM 103 destroyed 2026-12-19. Old data only, until retention |

Example queries:

```
{namespace="bitcoin-core", container="bitcoind"}
{namespace="electrs", container="electrs"}
{job="authlog", host=~"nextcloud|pihole"} |~ `(?i)invalid|failed|failure`
```

`app` on pods is filled only from the `app.kubernetes.io/name` label; the gitops apps use `app:`, so filter them by `namespace` + `container`. See the [shutdown runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).

## Storage

Data lives on a Longhorn RWX PVC with 2 replicas across the 2 nodes. Longhorn backups are stored on the NFS share at `192.168.1.224:/srv/backup/nfs/loki` (served by the Nextcloud VM).

## Config files

| File | Description |
|------|-------------|
| `config/configmap.yaml` | Kubernetes ConfigMap with the full `loki.yaml` config |

