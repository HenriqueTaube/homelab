# Longhorn — all backups failing with `no space left on device` — bitcoin-core's 1.3 TB volume filled the NFS backup disk

> Related: [Longhorn backup target unavailable](./longhorn-backup-target-unavailable.md) — the previous time backups stopped silently, because the NFS server was down. This time NFS was up but full. The bitcoin-core volume comes from [Bitcoin Core — init](./bitcoin-core-kubernetes-init-knots-vm-migration.md), and the volume was re-bound in [Bitcoin Core — `Input/output error` during IBD](./bitcoin-core-io-error-talos-oom-longhorn-pvc-recreated-empty.md).

## What happened

Longhorn backups had stopped. I assumed it was because of the 1+ TB bitcoin-core PVC. The CronJob was actually running fine — **every backup was failing**.

The bitcoin-core PVC (~1.27 TiB) was created on 2026-11-09 without any recurring-job label. A volume with no recurring-job label falls into the `default` group automatically, so the `backups` RecurringJob picked it up. On 2026-11-25 it tried to back it up to the `default` target, filled the NFS disk on the nextcloud VM, and failed at **26%**. Longhorn doesn't clean up the blocks of a failed backup, so the disk stayed full. Both backup targets live on the same disk (`nfs2` is a subfolder of `nfs`), so every backup after that failed on both targets — even after bitcoin-core was taken out of the `default` group.

Fixed by labeling the bitcoin-core PVC into an empty group (`none`), deleting the partial bitcoin backup from the NFS, and running the scheduled job by hand.

**Root cause:** the bitcoin-core PVC had no recurring-job label, so it landed in the `default` backup group, and its partial backup filled the shared NFS disk.

**Status: solved.** Test backup from the `backups` CronJob: all volumes `Completed`, bitcoin-core excluded (confirmed 2026-12-07).

## Environment

| Item | Value |
|---|---|
| Longhorn | v1.11.1 |
| RecurringJob | `backups` (`longhorn-system`) — task `backup`, cron `0 1 */2 * *`, groups `[default]`, retain 2, concurrency 1 |
| CronJob | `backups` (`longhorn-system`), created by Longhorn from the RecurringJob |
| NFS server | nextcloud VM, `192.168.1.224` |
| Volume | `pvc-864ed79b-987f-4ce2-afa8-911a12e480f5`, 1,395,864,371,200 bytes (~1.27 TiB), StorageClass `longhorn-bitcoin` (`reclaimPolicy: Retain`) |

Backup targets — **same disk**:

| Target | URL | Used by |
|---|---|---|
| `default` | `nfs://192.168.1.224:/srv/backup/nfs/nfs2` | StorageClass `longhorn-2`, and where the bitcoin backup went |
| `nfs` | `nfs://192.168.1.224:/srv/backup/nfs` | — |

`nfs2` is a **subfolder** of `/srv/backup/nfs`. A large volume on either target fills both.

## Symptoms

- No new `Completed` backup since 2026-11-25 in the Longhorn UI.
- Backup targets still `AVAILABLE true` — **looked healthy**.
- `Backup` CRs in `Error`:
  ```
  failed to write data during saving blocks: close .../nfs2/backupstore/volumes/6c/fc/pvc-864ed79b-.../blocks/a0/30/a03055fc....blk.tmp...: no space left on device
  failed to create backup to nfs://192.168.1.224:/srv/backup/nfs/nfs2 for volume pvc-003a200b-...: mkdir .../locks: no space left on device
  ```

## Timeline

> UTC.

| When | Event |
|---|---|
| 2026-11-09 | bitcoin-core deployed (1300Gi volume). PVC with no recurring-job label → `default` group |
| 2026-11-23 02:01–02:04 | Normal backups `Completed` (targets `nfs` and `default`) |
| 2026-11-25 01:00–01:02 | Other volumes `Completed`. **Last good backup** |
| 2026-11-25 01:02:43 | Backup of the bitcoin volume starts (`backup-9882444193304437`) on target `default` |
| 2026-11-25 01:31:55 | That backup fails at **26%**: `no space left on device`. Partial blocks left on the NFS |
| 2026-11-25 → 12-07 | No backup `Completed` |
| before 12-07 | Commit `35e6ce7`: `source` + `none` labels in bitcoin-core's `patch-pvc.yaml`. Commit `6a17a22`: bitcoin-core commented out in `clusters/homelab/apps/kustomization.yaml` (namespace removed, volume kept by `Retain`) |
| 2026-12-07 01:00–01:45 | Scheduled job runs. 7 backups `Error`, all `no space left on device`, on both targets |
| 2026-12-07 | Diagnosis, partial backup and `Error` CRs cleaned up, test backup: all `Completed`, bitcoin excluded |

## Diagnosis

### 1. RecurringJob and CronJob — running, not suspended

```bash
kubectl -n longhorn-system get recurringjobs.longhorn.io -o wide
kubectl -n longhorn-system get cronjobs
```
```
NAME      GROUPS        TASK     CRON          RETAIN   CONCURRENCY   AGE    LABELS
backups   ["default"]   backup   0 1 */2 * *   2        1             168d   {}

NAME      SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
backups   0 1 */2 * *   <none>     False     0        10h             168d
```

Not suspended, last run 10 h earlier. **The scheduler was fine.**

### 2. Backup targets — `AVAILABLE true`, red herring

```bash
kubectl -n longhorn-system get backuptargets.longhorn.io
```
```
NAME      URL                                        CREDENTIAL   LASTBACKUPAT   AVAILABLE   LASTSYNCEDAT
default   nfs://192.168.1.224:/srv/backup/nfs/nfs2                5m0s           true        2026-12-07T11:42:35Z
nfs       nfs://192.168.1.224:/srv/backup/nfs                     5m0s           true        2026-12-07T11:42:35Z
```

Rules out NFS being down (the cause [last time](./longhorn-backup-target-unavailable.md)). But **`AVAILABLE true` only means the NFS mounts — it says nothing about free space.**

### 3. bitcoin-core volume — already out of the backup

```bash
kubectl -n longhorn-system get volume pvc-864ed79b-987f-4ce2-afa8-911a12e480f5 --show-labels
```
```
NAME                                       DATA ENGINE   STATE      ROBUSTNESS   SCHEDULED   SIZE            NODE   AGE   LABELS
pvc-864ed79b-987f-4ce2-afa8-911a12e480f5   v1            detached   unknown                  1395864371200          27d   backup-target=default,longhornvolume=pvc-864ed79b-...,recurring-job-group.longhorn.io/none=enabled,...
```

Already had `recurring-job-group.longhorn.io/none=enabled` and no `default` — so it was no longer being backed up. `kubectl -n bitcoin-core get pvc` returned `namespaces "bitcoin-core" not found`, expected since the app was commented out in Flux (commit `6a17a22`). So the bitcoin volume wasn't the *current* job's problem; something it had left behind was.

### 4. `Backup` CRs — the actual error

```bash
kubectl -n longhorn-system get backups.longhorn.io -o custom-columns=NAME:.metadata.name,VOL:.status.volumeName,STATE:.status.state,PROGRESS:.status.progress,ERR:.status.error | grep -v Completed
```
```
backup-9882444193304437   Error   26   failed to write data during saving blocks: close /var/lib/longhorn-backupstore-mounts/192_168_1_224/srv/backup/nfs/nfs2/backupstore/volumes/6c/fc/pvc-864ed79b-987f-4ce2-afa8-911a12e480f5/blocks/a0/30/a03055fc....blk.tmp...: no space left on device
backup-dc2797035a474d9d   Error   0    ... failed to create backup to nfs://192.168.1.224:/srv/backup/nfs/nfs2 for volume pvc-003a200b-...: mkdir .../locks: no space left on device
backup-02e09a5f613549a7   Error   0    ... failed to create backup to nfs://192.168.1.224:/srv/backup/nfs for volume pvc-3f982e45-...: mkdir .../locks: no space left on device
```

Five more backups from 2026-12-07 had the same error (`pvc-e163a298`, `pvc-1625423a`, `pvc-b74c3dde`, `pvc-6f2b3eca`, `pvc-64b9ed3b`). They failed even creating the lock file, on **both** targets. The full disk only shows up in the `Backup` CR's `status.error` — nowhere else in the UI.

## Fix

### 1. Keep bitcoin-core out of the backup (Git, commit `35e6ce7`)

`apps/bitcoin-core/overlays/homelab/patch-pvc.yaml`:

```yaml
metadata:
  labels:
    recurring-job.longhorn.io/source: enabled        # Longhorn copies recurring-job labels from the PVC to the volume
    recurring-job-group.longhorn.io/none: enabled    # group with no RecurringJob -> volume leaves "default"
```

Why this way:

- A volume with **no** recurring-job label goes into `default`. To exclude it, it needs *some* group label. `none` has no RecurringJob, so the volume ends up with no job. Per the Longhorn docs, labels of groups without a RecurringJob aren't removed, so the label sticks.
- Without `recurring-job.longhorn.io/source: enabled`, Longhorn ignores recurring-job labels on the PVC (`scheduling-backups-and-snapshots.md`). Putting it on the PVC keeps it declared in Git and enforced by Flux, instead of a hand-edited volume label.
- No backup of the chain at all: it can be re-downloaded and the volume is bigger than the NFS disk (decided at [init](./bitcoin-core-kubernetes-init-knots-vm-migration.md)).
- The RecurringJob itself was left untouched.

Confirmed on the volume by the `none=enabled` label (diagnosis step 3).

### 2. Delete the partial bitcoin backup on the NFS

On the nextcloud VM. The bitcoin backup went to target `default`, so it's under `nfs2`. The first `ls` was in `/srv/backup/nfs/backupstore/volumes` (target `nfs`) and found no `6c` folder — **look under `nfs2`**.

```bash
df -h /srv/backup/nfs
du -sh /srv/backup/nfs/backupstore /srv/backup/nfs/nfs2/backupstore
du -sh /srv/backup/nfs/nfs2/backupstore/volumes/6c/fc/*
rm -rf /srv/backup/nfs/nfs2/backupstore/volumes/6c/fc/pvc-864ed79b-987f-4ce2-afa8-911a12e480f5
```

No other volume uses that folder, so the good backups of the other apps stayed intact. The `df`/`du` output and how much space was freed were **not recorded**.

### 3. Delete the `Error` backup CRs (cleanup only)

```bash
kubectl -n longhorn-system get backups.longhorn.io -o jsonpath='{range .items[?(@.status.state=="Error")]}{.metadata.name}{"\n"}{end}' | xargs -r kubectl -n longhorn-system delete backups.longhorn.io
```

First attempt was pasted as one line with `\ |` in the middle. The `\` escaped the space, `kubectl get` got `" "` as a name and answered `Error from server (NotFound): backups.longhorn.io " " not found`. Nothing was deleted. The single-line version above works.

### 4. Run the scheduled job now

```bash
# or in k9s: :cronjob → backups → t
kubectl -n longhorn-system create job --from=cronjob/backups backup-teste-manual
```

Result: every backup `Completed`, none for `pvc-864ed79b`.

Test with the CronJob, **not** "Create Backup" in the UI: a manual backup doesn't go through the `default` group, so it doesn't prove bitcoin is excluded, and `retain: 2` doesn't prune manual backups, so they pile up on the NFS. The Longhorn 1.11.1 UI has no button to run a recurring job now.

### Verification

```bash
# job and targets
kubectl -n longhorn-system get recurringjobs.longhorn.io,cronjobs
kubectl -n longhorn-system get backuptargets.longhorn.io

# bitcoin out of the backup: must have "none=enabled" and no "default"
kubectl -n longhorn-system get volume pvc-864ed79b-987f-4ce2-afa8-911a12e480f5 --show-labels

# recent backups: all Completed, none for pvc-864ed79b
kubectl -n longhorn-system get backups.longhorn.io -o custom-columns=NAME:.metadata.name,VOL:.status.volumeName,STATE:.status.state,ERR:.status.error --sort-by=.metadata.creationTimestamp | tail -15

# NFS free space
ssh nextcloud@192.168.1.224 'df -h /srv/backup/nfs'
```

## Open question — why are there no `Backup` CRs between 2026-11-25 and 2026-12-07?

The cron runs every 2 days, so there should have been `Error` CRs from ~11-27, 11-29, 12-01, 12-03 and 12-05. Only 2026-11-25 and 2026-12-07 show up. **Not investigated.** Possibly the `Error` CRs were cleaned up or the jobs never created a CR; checking the `longhorn-manager` logs (or Loki) for those dates would tell.

## Follow-ups

- [ ] Alert on backup failures: `Backup` CRs in `Error`, or `no space left on device` in `longhorn-manager` logs (Grafana/Loki). Both times backups stopped, they failed silently.
- [ ] Watch NFS free space on the nextcloud VM (`df -h /srv/backup/nfs`).
- [ ] Delete the test Job: `kubectl -n longhorn-system delete job backup-teste-manual`.
- [ ] Decide whether two targets on the same disk make sense (`default` = `nfs2`, subfolder of `nfs`).
- [ ] Declare the RecurringJob `backups` in Git (already in the backlog `tasks/2026-11-09-melhorias-gitops.md`).
- [ ] Every new PVC: decide backup or no backup with a label at creation time — no label means `default`, whatever the size.
- [ ] When bitcoin-core goes back into Flux, check the volume still has `none=enabled` and no `default`.
