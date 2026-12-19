# Longhorn Backups

Longhorn automatically backs up all volumes to NFS on the Nextcloud VM.

## Backup targets

| Name | URL | Used by |
|------|-----|---------|
| `default` | `nfs://192.168.1.224:/srv/backup/nfs/nfs2` | `longhorn-2` volumes |
| `nfs` | `nfs://192.168.1.224:/srv/backup/nfs` | the rest |

`nfs2` is a subfolder of `nfs`: both share the same disk on the Nextcloud VM. If one fills it, both fail, while Longhorn still shows `AVAILABLE true`. See [Longhorn — backups failing, NFS full](../../runbooks/longhorn-backups-failing-nfs-full-bitcoin-core-volume.md).

## Recurring job

| Setting | Value |
|---------|-------|
| Name | `backups` |
| Schedule | `0 1 */2 * *` — every 2 days at 01:00 |
| Group | `default` (all volumes in this group are backed up) |
| Retain | 2 backups |
| Task | backup |
| Compression | lz4 |

All PVCs in the `default` group are backed up automatically. To add a volume to the group, set the label `recurring-job-group.longhorn.io/default: enabled` on the volume in the Longhorn UI.

A volume with **no** recurring-job label falls into `default` too. The bitcoin-core and electrs PVCs are kept out on purpose with `recurring-job.longhorn.io/source: enabled` + `recurring-job-group.longhorn.io/none: enabled` (the empty `none` group): a 1.3 TB backup once filled the NFS disk and broke every other backup.

## NFS path on Nextcloud VM

Backups land at `/srv/backup/nfs` on the Nextcloud VM (`192.168.1.224`).

When a backup fails, check the free space there first: `df -h /srv/backup` on the Nextcloud VM.
