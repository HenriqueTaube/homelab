# Grafana

Grafana running in the Kubernetes cluster on Talos OS. Manifests are managed in the [gitops](https://github.com/HenriqueTaube/gitops) repo.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `grafana` |
| Database | PostgreSQL via Longhorn (`pg-grafana-longhorn`) |
| Storage | Longhorn (2 replicas), backup on NFS at `192.168.1.224` |

## Database

Grafana uses PostgreSQL via CloudNativePG operator instead of the default SQLite.

| Setting | Value |
|---------|-------|
| Type | PostgreSQL |
| Host | `pg-grafana-longhorn-rw.grafana-longhorn-db.svc.cluster.local:5432` |
| Database | `grafana` |
| User | `grafana` |
| SSL | disabled |
| Password | stored in Kubernetes Secret (gitops repo) |

## Data sources

| Name | Type | URL |
|------|------|-----|
| loki | loki | `http://loki.loki.svc.cluster.local:3100` |
| prometheus | prometheus | `http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090` |

## Dashboards

| File | Description |
|------|-------------|
| `config/proxmox.json` | `proxmox` dashboard (uid `adfrk6h`): Loki log panels for the Proxmox VMs and the cluster. Imported by hand (Dashboards > Import, overwrite). Panel list below |
| `config/Global-1786058781827.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) — cluster-wide overview |
| `config/Nodes-1786058801144.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) — per-node resource usage |

### `proxmox` dashboard panels

State after 2026-12-19 (Knots VM destroyed; bitcoind/electrs moved to the cluster). All panels use the `loki` datasource.

| Panel | Query | Source |
|-------|-------|--------|
| Backup Longhorn | `{namespace="longhorn-system"} \|~ "Completed"` | cluster |
| ssh | `{job="authlog", host=~"nextcloud\|pihole"} \|~ "(?i)invalid\|failed\|failure"` | Nextcloud `.224` + Pi-hole `.233` |
| ultimo backup ok | `{job="borg"} \|= "ultimo backup"` | Nextcloud `.224` |
| bitcoind | `{namespace="bitcoin-core", container="bitcoind"}` | cluster |
| nextcloud warning | `{host="nextcloud"} \|= "warning"` | Nextcloud `.224` |
| electrs | `{namespace="electrs", container="electrs"}` | cluster |
| nextcloud errors | `{host="nextcloud"} \|= "error\|Error\|..."` | Nextcloud `.224`. **Broken:** `\|=` matches the literal text with the pipes, so it never matches. Fix: `\|~ "(?i)(error\|fatal\|exception\|fail)"` |
| disk problem nextcloud | `{job="syslog"} \|= "error" \|~ "(?i)(disk\|filesystem\|I/O)"` | Nextcloud `.224` |
| error borg | `{job="borg"} \|= "borg error"` | Nextcloud `.224` |

Removed on 2026-12-19: "disk problem knots" (`{job="syslog_knots"}`). The "ssh" panel filters by `host` so the old Knots `authlog` lines don't show up. See the [runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).
