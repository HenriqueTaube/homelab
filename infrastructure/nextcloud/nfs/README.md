# NFS Server — Nextcloud VM

The Nextcloud VM also acts as an NFS server for the Kubernetes cluster, providing storage for service volumes and Longhorn PVC backups.

## Export

| Path | Network | Options |
|------|---------|---------|
| `/srv/backup/nfs` | `192.168.1.0/24` | `rw, sync, no_subtree_check, no_root_squash` |

## Directory layout

```
/srv/backup/nfs/
├── backupstore/   ← Longhorn backup target (all PVC snapshots)
├── forgejo/       ← NFS volume for Forgejo
├── forgejo-mysql/ ← NFS volume for Forgejo MySQL
├── grafana/       ← NFS volume for Grafana
├── loki/          ← NFS volume for Loki
├── longhorn/      ← NFS volume for Longhorn
├── wireguard/     ← NFS volume for WireGuard
└── nfs2/          ← Longhorn backup target `default` (used by `longhorn-2`)
```

The `forgejo`, `forgejo-mysql`, `grafana`, `loki`, `longhorn` and `wireguard` folders date from before Longhorn, when apps used NFS volumes directly. Those apps now use Longhorn PVCs (see [`kubernetes/longhorn`](../../../kubernetes/longhorn/README.md)), so the folders are probably leftovers; check before deleting. Longhorn backups go to `backupstore/` under both targets (`nfs` and `nfs/nfs2`), which share this one disk.

## Install on a fresh VM

```bash
sudo apt install nfs-kernel-server

# Create the export directory
sudo mkdir -p /srv/backup/nfs

# Copy exports config
sudo cp exports /etc/exports

# Apply and start
sudo exportfs -ra
sudo systemctl enable --now nfs-kernel-server
```

