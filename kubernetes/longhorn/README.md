# Longhorn

Distributed persistent storage for the Kubernetes cluster. Manifests are managed in the [gitops](https://github.com/HenriqueTaube/gitops) repo under `infrastructure/longhorn`.

## Stack

| Component | Details |
|-----------|---------|
| Namespace | `longhorn-system` |
| Version | `v1.11.1` |
| Replicas | 2 (one per node), except `longhorn-bitcoin` (1) |
| StorageClasses | `longhorn` (default, from the install), `longhorn-2`, `longhorn-bitcoin` |
| Backup targets | NFS at `192.168.1.224:/srv/backup/nfs` and `.../nfs/nfs2` (same disk) |
| Backup schedule | Every 2 days at 01:00, keeps 2 backups (bitcoin volumes excluded) |

## Nodes with Longhorn storage

| Node | IP | Longhorn disk | Hardware | Mount | Tag |
|------|----|---------------|----------|-------|-----|
| `worker-prox` | `192.168.1.152` | `hd-barracuda` | Seagate ST500VT003 500GB HDD, Proxmox VM 108 `scsi2` (replaced the failing ST500LM012 on 2026-09-30) | `/var/mnt/longhorn` | — |
| `worker-prox` | `192.168.1.152` | `ssd-bitcoin` | ~1.95 TB: Crucial BX500 1TB + Kingston A400 960GB joined on the Proxmox host (the old Knots VM disks), VM 108 `scsi3` | `/var/mnt/bitcoin` | `bitcoin` |
| `worker-rasp` | `192.168.1.91` | `ssd` | Kingston A400 120GB SSD on a USB adapter (`uas`; hung twice under rebuild load) | `/var/mnt/ssd/longhorn` | — |

The disks are mounted by Talos `UserVolumeConfig` (always at `/var/mnt/<name>`), selected by VM SCSI slot on `worker-prox`.

## StorageClasses

| Class | Replicas | Used by |
|-------|----------|---------|
| `longhorn` | Longhorn default (created by the install, default class) | Forgejo, Forgejo DB, Loki, mempool DB, WireGuard |
| `longhorn-2` | 2, one per node | CloudNativePG clusters of Grafana and n8n, n8n data and dump PVCs. **The CNPG volumes were lowered to 1 replica by hand on 2026-12-31** (see below) |
| `longhorn-bitcoin` | 1, `strict-local`, `diskSelector: bitcoin`, `Retain` (defined in gitops `apps/bitcoin-core`) | bitcoin-core (1300Gi) and electrs (150Gi), pinned to `worker-prox` |

**CNPG volumes on 1 replica (outside Git).** CNPG already keeps one copy per instance, so 2 instances × 2 Longhorn replicas meant 4 copies of each database and one replica of every instance on the Pi. On 2026-12-31 the worker-rasp `ssd` was fully allocated (108 / 109.44 Gi) while only 62.95 Gi was used, and the n8n Postgres volume went degraded. The Grafana and n8n Postgres volumes were set to 1 replica in the Longhorn UI. New CNPG PVCs still get 2 replicas from `longhorn-2`. See [the runbook](../../runbooks/longhorn-worker-rasp-ssd-allocation-full-cnpg-volumes-1-replica.md).

**Allocated vs used.** Volumes are thin. With `storage-over-provisioning-percentage=100`, a replica is scheduled only if the sum of the nominal sizes on the disk fits, even when the disk is half empty. The worker-rasp `ssd` is the tight one. **PVCs can't shrink**: a smaller size in Git is rejected and blocks the whole Flux Kustomization. Never delete a PVC to recreate it smaller: `reclaimPolicy: Delete` deletes the data.

The chain and the electrs index are too big for the other disks and can be rebuilt from the network, so they keep one copy and no backup. See the [Bitcoin Core init runbook](../../runbooks/bitcoin-core-kubernetes-init-knots-vm-migration.md).

## Why Longhorn

Before Longhorn, persistent storage used plain Kubernetes PVs — volume data only existed on the node where it was first created. Pods had to be pinned with `nodeSelector` or they would fail to mount their data on a different node.

Longhorn replicates volumes across both nodes (2 replicas), so pods can schedule freely and data is always available. Volumes are also backed up automatically to NFS (except the bitcoin ones, see above).

## Talos requirements

Longhorn on Talos needs two extra steps that are not in the standard install guide:

1. **System extensions** — `iscsi-tools` and `util-linux-tools` must be baked into the node image via the Talos Image Factory. See `config/talos-schematic.yaml`.
2. **kubelet extraMounts** — `rshared` bind mount for `/var/lib/longhorn` must be configured in each worker machine config.

See `INSTALL.md` for the full step-by-step.

## Files

| File | Description |
|------|-------------|
| `INSTALL.md` | Full installation guide for Talos |
| `BACKUP.md` | Backup targets, recurring job, useful commands |
| `config/storageclass.yaml` | `longhorn-2` StorageClass with 2 replicas |
| `config/talos-schematic.yaml` | Talos Image Factory schematic with required extensions |


