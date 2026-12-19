# Proxmox

Proxmox VE hypervisor running all VMs and the Kubernetes nodes for the homelab.

## Host

| | |
|-|--|
| IP | `192.168.1.110` |
| Proxmox VE | 9.1.6 |
| Kernel | Linux 6.17.13-2-pve |
| CPU | Intel Core i5-8400 @ 2.80GHz — 6 cores, 1 socket |
| RAM | 24 GB |
| Boot disk | NVMe SSD 256 GB |
| Motherboard | [C246 ITX NAS Motherboard](https://aliexpress.com/item/1005009139151621.html) (AliExpress) — 8x SATA 3.0 |

## VMs

| ID | Name | CPU | RAM | OS Disk | Role |
|----|------|-----|-----|---------|------|
| 102 | nextcloud | 3 cores | 6 GB | 38G | Nextcloud + NFS server |
| 104 | pihole | 2 cores | 2 GB | 16G | DNS / DHCP (Pi-hole) |
| 107 | controlplane | 4 cores | 4 GB | 32G | Talos Kubernetes controlplane |
| 108 | worker | 6 cores | 12 GB | 32G | Talos Kubernetes worker (worker-prox) |

VMs 107 and 108 run Talos OS — provisioned via nocloud ISO.

VM 103 (`knots`, `192.168.1.151`, Bitcoin Knots + electrs) was **destroyed on 2026-12-19** (`qm destroy 103`). Bitcoin now runs in the cluster (`apps/bitcoin-core`, `apps/electrs`). See [`infrastructure/knots-bitcoin`](../knots-bitcoin/README.md) and the [shutdown runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).

## Disks

| VM | Device | Disk | Size | Purpose |
|----|--------|------|------|---------|
| 102 | scsi1 | Kingston SA400S37 960GB | 960 GB | Nextcloud data |
| 102 | scsi3 | WDC WD10EURX 1TB | 1 TB | `/srv/backup`: Borg repo + NFS export (Longhorn backups) |
| 108 | scsi2 | Seagate ST500VT003 500GB | 500 GB | Longhorn disk `hd-barracuda` (replaced the failing ST500LM012 on 2026-09-30) |
| 108 | scsi3 | Crucial BX500 1TB + Kingston SA400S37 960GB (~1.95 TB, see below) | ~1.95 TB | Longhorn disk `ssd-bitcoin`: bitcoin-core chain + electrs index, `backup=0` |

All passthrough disks are connected via SATA directly to the motherboard.

VM 108's `scsi3` is the bitcoin-core disk (see the [Bitcoin Core init runbook](../../runbooks/bitcoin-core-kubernetes-init-knots-vm-migration.md)). It is almost certainly the two SSDs that VM 103 (`knots`) used, `ata-KINGSTON_SA400S37960G_50026B7687897116` + `ata-CT1000BX500SSD1_2411E89FFAF6` (LVM `vg_knots` on the host, ~1954 GB): the gitops Longhorn README describes `ssd-bitcoin` that way and the size matches. `qm destroy 103` doesn't touch physical passthrough disks. **Not yet confirmed on the host, and don't wipe them:** check with `qm config 108 | grep scsi` and `lsblk -o NAME,SIZE,MODEL,SERIAL`. The other Kingston 960GB (`...6926`) is Nextcloud's data disk.

## Network

Single bridge `vmbr0` on `192.168.1.110/24`, gateway `192.168.1.1`.  
DNS: Pi-hole at `192.168.1.233`.

## Config files

`config/` holds copies of `/etc/pve/jobs.cfg`, `storage.cfg`, `vzdump.conf`, `/etc/network/interfaces`, `/etc/fstab` and `/etc/pve/qemu-server/<id>.conf` (`config/nodes/`). **They are older than the live host**: `nodes/108.conf` still has the old ST500LM012, the balloon and no `scsi3`; `fstab` has the pendrive line without `nofail` (fixed on the host on 2026-09-25); `jobs.cfg` still lists VM 103 and says `enabled 0`. Re-copy them from the host. VM 103's last config was moved to [`infrastructure/knots-bitcoin/config/proxmox-vm-103.conf`](../knots-bitcoin/config/proxmox-vm-103.conf).

## Backups

vzdump job every Sunday at 01:00, zstd compression, all VMs (102, 104, 107, 108; 103 was destroyed on 2026-12-19).  
If the job lists VM IDs explicitly rather than "all", remove 103 from it: `qm destroy` without `--purge` does not edit backup jobs (check `/etc/pve/jobs.cfg`).  
Backup target: USB pendrive plugged directly into the host, formatted ext4.  
Retention: 2 backups.

NFS was tested as backup target but caused the host to freeze under sustained I/O — see runbook [proxmox-vzdump-backup-freeze-failing-disk](../../runbooks/proxmox-vzdump-backup-freeze-failing-disk.md).
