# Grafana

Grafana running in the Kubernetes cluster on Talos OS. Manifests are managed in the [gitops](https://github.com/HenriqueTaube/gitops) repo.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `grafana` |
| Database | PostgreSQL via Longhorn (`pg-grafana-longhorn`) |
| Storage | Longhorn `longhorn-2`, backup on NFS at `192.168.1.224`. The two CNPG instance volumes have 1 Longhorn replica each since 2026-12-31 (set by hand; [runbook](../../runbooks/longhorn-worker-rasp-ssd-allocation-full-cnpg-volumes-1-replica.md)) |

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
| loki (uid `dfkadlswcwf0gf`, default) | loki | `http://loki.loki.svc.cluster.local:3100` |
| prometheus (uid `efub09opyu60wc`) | prometheus | `http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090` |

Provisioned from gitops `configmap-datasources.yaml` since 2026-12-28, read-only in the UI. Keep the uids: every dashboard panel references them.

Grafana 12 stores dashboards in the `resource` table (unified storage), not in `dashboard`, which is empty. Query in the [runbook](../../runbooks/project-automated-updates-n8n-flux.md#grafana-12-stores-dashboards-in-resource-not-dashboard). Before an upgrade, take a `pg_dump` (same runbook): a new version migrates the schema.

## Dashboards

Since 2026-12-28 (gitops `5bf8e10`), datasources and dashboards are **provisioned from the gitops repo** (`platform/grafana/overlays/homelab/`): the datasources from a ConfigMap, the dashboards from `dashboards/*.json` through a `configMapGenerator`. Changes saved in the Grafana UI are not kept (`allowUiUpdates: false`), and importing by hand is no longer the way to update them.

The files below are the documentation and backup copies. The gitops copies have other names (`proxmox.json`, `kubernetes-views-global.json`, `kubernetes-views-nodes.json`) and were copied from here at commit `ce26b19`. To change a dashboard: edit in Grafana, export the JSON, update it here, copy it to gitops `dashboards/`, push. Full steps in the [runbook](../../runbooks/project-automated-updates-n8n-flux.md#how-to-change-a-grafana-dashboard).


| File | Description |
|------|-------------|
| `config/proxmox.json` | `proxmox` dashboard (uid `adfrk6h`): Loki log panels for the Proxmox VMs and the cluster. Panel list below |
| `config/Global-1786058781827.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) — cluster-wide overview |
| `config/Nodes-1786058801144.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) — per-node resource usage |

### `proxmox` dashboard panels

State on 2026-12-28 (dashboard version 15, exported from Grafana 12.4.1, plus the three query fixes below). All panels use the current Loki datasource (uid `dfkadlswcwf0gf`).

| Panel | Query | Source |
|-------|-------|--------|
| Backup Longhorn | `{namespace="longhorn-system"} \|~ "Completed"` | cluster |
| ssh | `{job="authlog", host=~"nextcloud\|pihole"} \|~ "(?i)invalid\|failed\|failure"` | Nextcloud `.224` + Pi-hole `.233` |
| ultimo backup ok | `{job="borg"} \|= "ultimo backup"` | Nextcloud `.224` |
| bitcoind | `{namespace="bitcoin-core", container="bitcoind"}` | cluster |
| nextcloud warning | `{host="nextcloud"} \|= "warning"` | Nextcloud `.224` |
| electrs | `{namespace="electrs", container="electrs"}` | cluster |
| nextcloud errors | `{host="nextcloud"} \|~ "(?i)(error\|fatal\|exception\|fail)"` | Nextcloud `.224` |
| disk problem nextcloud | `{job="syslog", host="nextcloud"} \|= "error" \|~ "(?i)(disk\|filesystem\|I/O)"` | Nextcloud `.224` |
| error borg | `{job="borg"} \|= "borg error"` | Nextcloud `.224` |

Fixed on 2026-12-28 (homelab `ce26b19`), live in Grafana through provisioning since gitops `5bf8e10`:
- "nextcloud errors": the query was `|= "error|Error|..."`, which matches that literal text with the pipes, so it never matched. It is now a case-insensitive regex with `|~`. Its query also pointed to an old datasource (`efgwq9itpyio0d`); it now uses `dfkadlswcwf0gf` like the other panels.
- "disk problem nextcloud": `{job="syslog"}` had no host filter, so it read syslog from every host; it now filters `host="nextcloud"`.

Removed on 2026-12-19: "disk problem knots" (`{job="syslog_knots"}`). The "ssh" panel filters by `host` so the old Knots `authlog` lines don't show up. See the [runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).
