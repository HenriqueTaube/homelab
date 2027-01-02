# Longhorn — n8n Postgres volume degraded: worker-rasp SSD fully *allocated* but only 57% used; CNPG volumes cut to 1 replica, PVC shrink in Git rejected

> Follows [n8n — init](./n8n-kubernetes-init-cnpg-metallb-lan.md) (the volume that went degraded) and touches the Grafana CNPG cluster (gitops `platform/grafana`). The worker-rasp USB SSD is the same disk as in [Longhorn — worker-rasp USB SSD hung again](./longhorn-worker-rasp-usb-ssd-uas-reset-power-cycle.md). Longhorn's two scheduling rules were already described in [Longhorn backups failing — NFS full](./longhorn-backups-failing-nfs-full-bitcoin-core-volume.md).

## What happened

On 2026-12-31 the Longhorn volume of the n8n Postgres (CNPG `pg-n8n`) was `degraded`: its second replica couldn't be scheduled.

The worker-rasp disk was not full of data. It was full of **allocation**: Longhorn counts the nominal size of every replica on the disk, and the two CNPG clusters (Grafana and n8n) each kept 2 instances × 2 Longhorn replicas, so every database had 4 copies and the Pi held one replica of each instance.

1. **First attempt: shrink the volumes in Git.** It doesn't work. Kubernetes rejects a smaller PVC, CNPG rejects a smaller `storage.size`, and a rejected object blocks the whole Flux Kustomization. Henrique reverted both commits.
2. **Fix:** in the Longhorn UI, Henrique set `numberOfReplicas` of the Grafana and n8n Postgres volumes from 2 to 1. Each database still has 2 copies, one per CNPG instance, on different PVCs. n8n was healthy right after ("já deu boa").

**Status:** fixed for the existing volumes. **The change is outside Git**, and the worker-rasp SSD is still close to its allocation limit.

## Environment

| Item | Value |
|---|---|
| Longhorn | v1.11.1, `storage-over-provisioning-percentage=100`, `storage-minimal-available-percentage=25` |
| Disk | worker-rasp `ssd`, Kingston A400 120 GB on USB (`uas`), path `/var/mnt/ssd/longhorn` |
| Disk state (Longhorn UI, 2026-12-31 ~14:45 UTC) | Size 109.44 Gi, 9 replicas, **Allocated 108 / 109.44 Gi**, **Used 62.95 / 109.44 Gi** |
| StorageClass | `longhorn-2`: 2 replicas, `reclaimPolicy: Delete` (`longhorn` too) |
| CNPG clusters | `pg-grafana-longhorn` (`grafana-longhorn-db`): 2 instances × 20Gi. `pg-n8n` (`n8n`): 2 instances × 5Gi. Both on `longhorn-2` |
| Storage nodes | 2: worker-prox (`hd-barracuda` HDD) and worker-rasp (`ssd`) |

## Timeline (UTC, 2026-12-31)

| Time | Event |
|---|---|
| before 14:29 | n8n Postgres volume `degraded` |
| 14:29 | `8c4464f` "down storage on grafana db and forgejo for degraded pvc n8n": Forgejo PVC (`patch-pvc-rwm.yaml`, class `longhorn`) 20Gi → 10Gi, Grafana CNPG `storage.size` 20Gi → 15Gi |
| 14:35 | `7d0f04d` "down storage onn8n pvc": n8n CNPG `storage.size` 5Gi → 3Gi |
| — | `flux reconcile`: the change doesn't apply |
| 14:39 | Henrique asks the kubernetes agent whether to delete the PVCs to get the new size. Answer: **no**, revert |
| 14:43 | `2f4765a` and `69aeabc` revert both commits |
| 14:45 | Longhorn UI: worker-rasp `ssd` allocated 108 / 109.44 Gi, used 62.95 Gi |
| ~14:49 | Grafana and n8n Postgres volumes set to 1 replica in the Longhorn UI; n8n OK |

## Diagnosis

### Allocated vs used

Longhorn volumes are thin. The UI shows two numbers per disk:

- **Used**: real data on the disk. 62.95 Gi (57%), so 42% free, above the 25% minimum. Real space was fine.
- **Allocated**: the sum of the nominal sizes of the replicas on the disk. 108 of 109.44 Gi.

With `storage-over-provisioning-percentage=100`, a new replica is scheduled only if the allocated sum plus its size stays within the disk size (minus reserved). 1.44 Gi was left, so the n8n Postgres replica (5Gi) didn't fit. **A disk can block scheduling while it is half empty.**

### Why the Pi was full of allocation

With 2 storage nodes and `longhorn-2` (2 replicas), every `longhorn-2` volume has one replica on the Pi. CNPG with `instances: 2` creates 2 PVCs, one per instance, so each database had 4 copies: 2 from Postgres replication × 2 from Longhorn. Grafana alone put 2 × 20Gi = 40Gi of allocation on the Pi, and n8n 2 × 5Gi.

The CNPG documentation recommends the opposite for Longhorn and Ceph (`storage.md`, "Block storage considerations (Ceph/Longhorn)"). CNPG already replicates the data, so the storage should keep 1 replica, with each instance on a different node and disk.

### Shrinking a PVC in Git: rejected, and it blocks Flux

What the kubernetes agent explained (the exact error wasn't pasted in the session):

- Kubernetes doesn't allow shrinking a PVC: `spec.resources.requests.storage: Forbidden: field can not be less than previous value`. **PVCs only grow.**
- The CNPG webhook also rejects a smaller `storage.size` on an existing `Cluster`.
- Flux applies a Kustomization as a whole. With one object rejected, nothing in that layer is applied: `platform` was blocked by the Grafana `Cluster`, and `apps` by the Forgejo PVC. `apps` also `dependsOn` `platform`.
- **Don't delete the PVC to "apply the new size".** `longhorn` and `longhorn-2` use `reclaimPolicy: Delete`: deleting the PVC deletes the volume and its data.

To really shrink a volume, migrate the data to a new, smaller PVC: a Longhorn backup or snapshot first, then a new PVC, a temporary pod to copy, and the workload switched to it. For CNPG, recreate one instance at a time, or build a new `Cluster` with `bootstrap.pg_basebackup` or `import`. None of this was done.

## Fix

In the Longhorn UI, on the volumes of the CNPG PVCs of `pg-grafana-longhorn` and `pg-n8n`: **Update Replicas Count → 1**. Longhorn deletes one replica of each. The other volumes are unchanged.

Result:

- Each database: 2 instances, each on its own PVC with 1 Longhorn replica. That gives 2 copies, kept by Postgres replication.
- About 20 + 5 Gi of allocation freed on the Pi, if Longhorn removed the Pi replicas of the instances that live on worker-prox. Not measured after the change.
- The n8n Postgres volume was scheduled and n8n kept working.

Equivalent command (read the volume names first):

```bash
kubectl get pvc -A -l cnpg.io/cluster -o custom-columns=NS:.metadata.namespace,PVC:.metadata.name,VOL:.spec.volumeName
kubectl -n longhorn-system patch volumes.longhorn.io <volume> --type merge -p '{"spec":{"numberOfReplicas":1}}'
```

### This is outside Git

The Longhorn `Volume` objects are not in Git, so Flux doesn't revert the change. But the clusters still use `longhorn-2` (2 replicas), so **every new CNPG PVC gets 2 replicas again**: CNPG recreating an instance, a higher `instances`, or n8n reinstalled. Then the Pi fills up again.

Henrique decided **not** to create a dedicated StorageClass now. The kubernetes agent's proposal, kept as a follow-up:

- `longhorn-cnpg` in `infrastructure/longhorn`: 1 replica, `dataLocality: strict-local`;
- the Grafana and n8n `cluster.yaml` switched to it.

Changing `storageClass` on an existing `Cluster` only affects future PVCs. Check whether the CNPG webhook accepts the change before doing it.

## Verification

Not run by the kubernetes agent:

```bash
# 1. The two instances of each database must have their single replica on different nodes
kubectl get pvc -A -l cnpg.io/cluster -o custom-columns=NS:.metadata.namespace,PVC:.metadata.name,VOL:.spec.volumeName
kubectl -n longhorn-system get replicas.longhorn.io -o custom-columns=VOL:.spec.volumeName,NODE:.spec.nodeID,DISK:.spec.diskPath
# 2. Replica count and health of every volume
kubectl -n longhorn-system get volumes.longhorn.io -o custom-columns=VOL:.metadata.name,REP:.spec.numberOfReplicas,STATE:.status.robustness
# 3. Which CNPG pod runs where
kubectl get pods -A -l cnpg.io/cluster -o wide
```

**If both instances of a database landed on the same node:** raise that volume to 2 replicas, wait for the rebuild on the other node, set it back to 1, and delete the old replica on the wrong node. The CNPG documentation describes the same procedure. Otherwise one disk failure takes the whole database.

Then check the worker-rasp `ssd` **Allocated** in the Longhorn UI (Node → disk).

## Risks

- **New 2-replica volumes may go degraded again.** The Pi SSD is still close to its allocation limit, and every `longhorn` and `longhorn-2` volume puts a replica there.
- **One copy of each database is on the Pi's USB SSD**, which has reset mid-operation twice. Accepted because the other instance is on worker-prox. This is an exception to "never the only copy on the Pi".
- **Raising over-provisioning** (e.g. 150%) would schedule at once, but it is a stopgap: if the volumes really grow, the 120 GB SSD fills up.

## Lessons

1. **Allocated ≠ used.** A degraded volume with a half-empty disk means the nominal sizes don't fit (over-provisioning), not the data.
2. **PVCs only grow.** Shrinking means migrating the data to a new PVC. Never delete a PVC with `reclaimPolicy: Delete` to "re-create it smaller".
3. **One rejected object blocks the whole Flux Kustomization**, and the layers that `dependsOn` it. Revert first, then think.
4. **Don't stack replication.** CNPG instances already replicate, so Longhorn replicas under them only multiply the space: 2 × 2 = 4 copies.
5. **Ask before deleting.** The question "devo excluir o pvc?" avoided losing the Grafana and Forgejo data.

## Follow-ups

- [ ] Run the [Verification](#verification): one replica per instance, on different nodes, for Grafana and n8n.
- [ ] Record the worker-rasp `ssd` Allocated value after the change.
- [ ] Optional: StorageClass `longhorn-cnpg` (1 replica, `strict-local`) for the CNPG clusters, so new PVCs don't come back with 2 replicas.
- [ ] Optional: lower other volumes to 1 replica where that's acceptable, or raise over-provisioning as a stopgap, if a new 2-replica volume goes degraded.
- [ ] Optional: really shrink the Forgejo PVC (20Gi) or the Grafana instances by migrating the data. That is the only way.

## Sources

- Kubernetes agent: inbox message of 2026-12-31 14:52 UTC; session `cae74d8f` of 2026-12-31 14:39 → 14:52 UTC (Henrique's Longhorn UI paste, the decision not to create a StorageClass).
- gitops on GitHub, read 2026-12-31: `8c4464f`, `7d0f04d` (diffs), reverts `2f4765a`, `69aeabc`; sizes back to 20Gi / 5Gi / 20Gi at `69aeabc`.
- CloudNativePG docs: `storage.md`, "Block storage considerations (Ceph/Longhorn)" (cited by the kubernetes agent, not reread here).
