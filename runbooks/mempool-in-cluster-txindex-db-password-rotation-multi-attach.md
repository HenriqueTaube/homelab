# Mempool — first day on in-cluster bitcoin-core: `Use -txindex` loop, DB password rotation without deleting the PVC, Multi-Attach on the MariaDB restart

> Follows [electrs — init](./electrs-kubernetes-init-mempool-to-bitcoin-core-rpcauth.md), where mempool was repointed from the Knots VM to `bitcoin-core` + `electrs` in the cluster, and [Mempool — init](./mempool-kubernetes-init.md), where the MariaDB user was baked wrong on first boot and the PVC was wiped. That wipe was fine on an empty database. **It is not the way to change a password now.** The RWO/`Recreate` problem is the same one as the RocksDB `LOCK` in the electrs runbook (Diagnosis 6).

## What happened

mempool was turned on in the cluster on 2026-12-14 (`e3f6f20`, line `- ../../../apps/mempool/overlays/homelab` uncommented in `clusters/homelab/apps/kustomization.yaml`). On 2026-12-15 three separate things came up:

1. **Morning:** the backend was stuck in a loop at block `980266`, retrying every second (`count: 600+`), with `No such mempool transaction. Use -txindex ...`. **bitcoin-core had no `txindex`.** Even with `MEMPOOL_BACKEND=electrum`, the mempool backend still asks Bitcoin Core for block transactions through `getrawtransaction` without a block hash. electrs only serves address lookups. Fixed by adding `txindex=1` to the bitcoin-core ConfigMap (`342bba7`).
2. **Evening:** password rotation for the mempool backend and its MariaDB (`dae7870`, together with the bitcoin-core and electrs secrets). The `platform/mempool-db` README said that changing credentials **requires deleting the PVC**. That would have wiped the database. The password was changed with `ALTER USER` inside MariaDB instead. The first try failed because of a shell line-continuation mistake.
3. **Restart of `mempool-mysql` (19:17 -03:00):** the new pod got stuck in `ContainerCreating` with `Multi-Attach error`. The Deployment uses the default `RollingUpdate` with a RWO PVC and 1 replica. The new pod was scheduled on `worker-prox` while the old one, on another node, still held the volume.

**Root cause (1):** `txindex` was never enabled on the in-cluster node. The [Bitcoin Core init](./bitcoin-core-kubernetes-init-knots-vm-migration.md) follow-up said mempool in `electrum` mode "needs electrs (or `txindex=1`)". **That was wrong: it needs both.** Whether the old Knots node had `txindex` was not checked.
**Root cause (3):** `strategy: RollingUpdate` (default) on a single-replica Deployment with a RWO volume. Already in the backlog since 2026-11-09.
**Status:** `txindex=1` committed. Whether the index finished building and the backend left the loop was **not recorded**. Password rotation committed. Multi-Attach result **not recorded** (expected to clear by itself in 1–2 min). `strategy: Recreate` and the other `mempool-db` fixes are written in the k8s agent's `out/`, **not in the repo yet**.

## Environment

| Item | Value |
|---|---|
| mempool backend | `apps/mempool`, `mempool-backend:v3.3.1` (own Forgejo build, arm64), pinned to `worker-rasp` |
| mempool DB | `platform/mempool-db`, Deployment `mempool-mysql`, `mariadb:11.6`, PVC `mempool-mysql-longhorn` (StorageClass `longhorn`, 10Gi, RWO), volume `pvc-003a200b-c63e-4113-a1a0-df143258edac` |
| Node | `apps/bitcoin-core`, Bitcoin Core 31.3, `rest=1`, `rpcauth` user `mempool` |
| Electrum | `apps/electrs`, `electrs.electrs.svc:50001`, `MEMPOOL_BACKEND=electrum` |

Where each password lives (values are never in this runbook):

| Side | File | Secret / key | Env var |
|---|---|---|---|
| Backend (client) | `apps/mempool/overlays/homelab/backend-secret.yaml` | `mempool-backend` / `database-password` | `DATABASE_PASSWORD` |
| Backend → bitcoind | same file | `mempool-backend` / `core-rpc-password` | `CORE_RPC_PASSWORD` (pairs with `rpcauth=mempool:...` in the bitcoin-core secret) |
| MariaDB (server) | `platform/mempool-db/base/secret.yaml` | `mempool-mysql` / `mysql-password` | `MARIADB_PASSWORD` |
| MariaDB root | same file | `mempool-mysql` / `mysql-root-password` | `MARIADB_ROOT_PASSWORD` |

`database-password` and `mysql-password` must be the same value.

MariaDB accounts (`SELECT user, host FROM mysql.user;`):

```
| mempool     | %         |
| root        | %         |
| healthcheck | 127.0.0.1 |
| healthcheck | ::1       |
| healthcheck | localhost |
| mariadb.sys | localhost |
| root        | localhost |
```

`healthcheck@*` and `mariadb.sys` are created by the image. Their password lives in `/var/lib/mysql/.my-healthcheck.cnf` and has nothing to do with the secrets.

## Symptoms

Backend log (`kubectl -n mempool logs deploy/mempool-backend`, UTC), repeating every second:

```
Dec 15 12:30:19 [144] ERR: Cannot fetch tx dd15ead3...6a66ae. Reason: No such mempool transaction. Use -txindex or provide a block hash to enable blockchain transaction queries. Use gett...
Dec 15 12:30:19 [144] WARN: Exception in runMainUpdateLoop() (count: 600). Retrying in 1 sec. Reason: Cannot fetch tx ... Use -txindex
    at Blocks.$getTransactionsExtended (/backend/package/api/blocks.js:183:23)
    at async Blocks.$updateBlocks (/backend/package/api/blocks.js:970:34)
    at async Server.runMainUpdateLoop (/backend/package/index.js:264:38)
Dec 15 12:30:19 [144] ERR: $updateBlocks stalled at "getting block data for 980266"
```

First `ALTER USER` attempt:

```
$ kubectl -n mempool exec -it deploy/mempool-mysql -c mysql -- \  mariadb -uroot -p -e "ALTER USER ..."
error: Internal error occurred: ... OCI runtime exec failed: exec failed: unable to start container process: exec: " ": executable file not found in $PATH
```

`mempool-mysql` restart (k9s describe):

```
Name:         mempool-mysql-7b8c4ccfbd-pb7bv
Node:         worker-prox/192.168.1.152
Annotations:  kubectl.kubernetes.io/restartedAt: 2026-12-15T19:17:58-03:00
Status:       Pending
  State: Waiting  Reason: ContainerCreating
Tolerations:  node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Normal   Scheduled           6s  default-scheduler        Successfully assigned mempool/mempool-mysql-7b8c4ccfbd-pb7bv to worker-prox
  Warning  FailedAttachVolume  7s  attachdetach-controller  Multi-Attach error for volume "pvc-003a200b-c63e-4113-a1a0-df143258edac" Volume is already used by pod(s) mempool-mysql-5d7cdf8659-td9gr
```

## Timeline

| Time (-03:00) | Event |
|---|---|
| 12-14 15:05 | `e3f6f20`: mempool turned on in `clusters/homelab/apps` |
| 12-15 ~09:30 | Backend stuck at block 980266 with `Use -txindex` |
| 12-15 09:41 | `342bba7`: `txindex=1` in `apps/bitcoin-core/base/configmap.yaml` |
| 12-15 evening | Password locations found; `ALTER USER` failed once (shell), then ran in the interactive prompt |
| 12-15 19:01 | `dae7870`: new passwords in the bitcoin-core, electrs, mempool backend and mempool-db secrets (all SOPS) |
| 12-15 19:17:58 | `rollout restart` of `mempool-mysql` |
| 12-15 19:21 | New pod on `worker-prox` stuck with `Multi-Attach error` |

## Diagnosis

### 1. `Use -txindex` — not the RPC password, not the node placement

The bitcoind **answered** the call, so authentication and connectivity were fine. A wrong password gives `401`/auth errors instead.

Running on a different node than bitcoind and electrs (mempool on `worker-rasp`) is a **red herring**. Everything goes through Services.

`MEMPOOL_BACKEND=electrum` was already set (checked in the live Deployment). In the mempool backend, the `electrum` mode only sends **address** queries to electrs. Block and transaction data still come from Bitcoin Core via `getrawtransaction`, called without a block hash (`Blocks.$getTransactionsExtended`). Without `txindex`, bitcoind only finds transactions still in its mempool.

The live ConfigMap had no `txindex` line:

```bash
kubectl -n bitcoin-core describe configmap bitcoin-core-config
```

```
bitcoin.conf:
----
# Bitcoin Core 29.x — mainnet full node (unpruned)
server=1
...
disablewallet=1
rest=1
...
```

**Red herring:** a local draft (`bitcoin_core/base/configmap.yaml` in the bitcoin agent's folder) did have `txindex=1`. That file is not what Flux applies.

### 2. `exec: " "` — a `\` in the middle of the line

The command was pasted as one line with `\` followed by spaces. **`\` only continues a line when it is the last character.** In the middle of a line it escapes the next character, so the escaped space became an argument `" "`, and the kubectl exec tried to run it as the binary.

### 3. Changing the password: the secret alone does nothing, and the README was wrong

The MariaDB image reads `MARIADB_USER`/`MARIADB_PASSWORD`/`MARIADB_ROOT_PASSWORD` **only on first boot with an empty datadir**. Changing `mysql-password` in the secret doesn't change the account in the database.

The `platform/mempool-db` README said to delete the PVC so it re-initializes. That came from the [first deploy](./mempool-kubernetes-init.md), when the database was empty. **With data in it, deleting the PVC wipes mempool's database.** The right way is `ALTER USER` (see Fix).

Why `'mempool'@'%'`: the backend connects from its pod IP (`10.244.x.x`, changes on every restart), never from `localhost`. A `'mempool'@'localhost'` account would refuse it. Restricting to `'10.244.%'` gains little because every pod is in that range. The real control is a NetworkPolicy (pending).

`root` exists twice (`root@%` and `root@localhost`). They are **separate accounts with separate passwords**. `kubectl exec ... mariadb -uroot -p` connects through the socket, so it uses `root@localhost`.

Rotating root was optional: `mysql-root-password` is in the SOPS-encrypted mempool-db secret and nothing uses it at runtime (no probe).

### 4. Multi-Attach — RollingUpdate on a RWO volume

`rollout restart` created a new ReplicaSet (`7b8c4ccfbd`). With `RollingUpdate`, the new pod is created **before** the old one is gone. It landed on `worker-prox` while the old pod (`5d7cdf8659-td9gr`), on another node, still had the volume attached. Even after the old pod disappears, Longhorn has to detach the volume from the old node before it can attach it to the new one, and the attach/detach controller retries with backoff.

Read-only checks:

```bash
kubectl -n mempool get pods -o wide
kubectl get volumeattachments | grep pvc-003a200b
kubectl -n longhorn-system get volumes.longhorn.io pvc-003a200b-c63e-4113-a1a0-df143258edac
kubectl -n mempool describe pod -l app=mempool-mysql | tail -20
```

Multi-Attach actually protected the data here. If both pods had landed on the same node, RWO would have allowed both, and two `mariadbd` would have opened the same datadir.

The output of these checks was **not recorded**, so how long it took to clear is unknown.

## Fix

### txindex — applied (`342bba7`)

```diff
 disablewallet=1
 rest=1
+txindex=1
```

```bash
# ConfigMap changes don't restart the pod
kubectl -n bitcoin-core rollout restart deploy/bitcoin-core

# txindex is built in the background from block 0; bitcoind keeps serving meanwhile
kubectl -n bitcoin-core exec deploy/bitcoin-core -- bitcoin-cli -datadir=/home/bitcoin/.bitcoin getindexinfo
#   txindex: { synced: false, best_block_height: N }  -> still building
#   txindex: { synced: true, ... }                    -> done; the mempool backend leaves the loop by itself
```

Building the index on an already-synced node takes hours and uses extra disk on the shared `longhorn-bitcoin` SSD (~339Gi left to schedule as of 12-14). The size was **not measured**.

### Password rotation — applied (`dae7870`)

Order matters: the database first, then the secrets, then restart the backend.

```bash
# 1. one line, no "\" — the SQL goes into the prompt, so the new password stays out of the zsh history
kubectl -n mempool exec -it deploy/mempool-mysql -c mysql -- mariadb -uroot -p
```

```sql
SELECT user, host FROM mysql.user;              -- check the host first
ALTER USER 'mempool'@'%' IDENTIFIED BY '<NEW_DB_PASSWORD>';
-- only if rotating root too: both accounts
ALTER USER 'root'@'%' IDENTIFIED BY '<NEW_ROOT_PASSWORD>';
ALTER USER 'root'@'localhost' IDENTIFIED BY '<NEW_ROOT_PASSWORD>';
FLUSH PRIVILEGES;
```

```bash
# 2. the same password on both sides
sops platform/mempool-db/base/secret.yaml                         # mysql-password (and mysql-root-password)
sops apps/mempool/overlays/homelab/backend-secret.yaml            # database-password (and core-rpc-password)
grep -c '^sops:' apps/mempool/overlays/homelab/backend-secret.yaml   # must be 1

# 3. if core-rpc-password changed: new rpcauth=mempool:... line in apps/bitcoin-core/overlays/homelab/secret.yaml
#    (generator in apps/bitcoin-core/README.md), then restart bitcoind

# 4. after Flux applies
kubectl -n mempool rollout restart deploy/mempool-backend
kubectl -n mempool logs deploy/mempool-backend --tail=50          # no "Access denied"
```

Between `ALTER USER` and the backend restart, connections the backend already has open keep working, but new ones are refused. Some `Access denied` in that window is expected.

**Red herring — "the mempool secret was plain text in Git":** the k8s agent read `backend-secret.yaml` without a `sops:` block and concluded that `45fad4f` had leaked it. On GitHub the file has the `sops:` block at `45fad4f` and at `dae7870`. The plain-text copy was most likely the local checkout, decrypted and not committed (**not confirmed**). The only real plain-text push was `5572301` on 12-14, already handled in the [electrs runbook](./electrs-kubernetes-init-mempool-to-bitcoin-core-rpcauth.md) (Diagnosis 5). To check a commit without printing anything:

```bash
git show <sha>:apps/mempool/overlays/homelab/backend-secret.yaml | grep -c '^sops:'   # 1 = encrypted
```

### Multi-Attach — immediate: wait; permanent: `Recreate` (written, NOT in the repo yet)

- Immediate: wait for Longhorn to detach (usually 1–2 min after the old pod is gone). **Don't** force-delete an old pod stuck in `Terminating` on a RWO volume before understanding why it's stuck.
- Permanent, in the k8s agent's `out/platform/mempool-db/` (rendered with `kubectl kustomize`, not yet committed):

| File | Change |
|---|---|
| `base/deployment.yaml` | `strategy: type: Recreate` (same as `apps/forgejo`) |
| `base/kustomization.yaml` | `secret.yaml` removed |
| `overlays/homelab/kustomization.yaml` | `secret.yaml` in `resources:`, plus the `patch-deployment.yaml` patch |
| `overlays/homelab/patch-deployment.yaml` | New: `not-ready`/`unreachable` tolerations of 30s (the pod had the default 300s) |
| `overlays/homelab/patch-pvc.yaml` | Backup labels (`recurring-job.longhorn.io/source: enabled`, `recurring-job-group.longhorn.io/default: enabled`) and `kustomize.toolkit.fluxcd.io/prune: disabled` |

```bash
git mv platform/mempool-db/base/secret.yaml platform/mempool-db/overlays/homelab/secret.yaml
git rm apps/mempool/base/service-knots.yaml apps/mempool/base/endpoints-knots.yaml
```

Moving the secret deletes nothing: same Secret, same name, same Flux Kustomization (`platform`). The Knots files are in no kustomization.

`storageClassName` stays `longhorn`. It's immutable on an existing PVC, and moving to `longhorn-2` would mean migrating the data.

### Verification

```bash
kubectl -n bitcoin-core exec deploy/bitcoin-core -- bitcoin-cli -datadir=/home/bitcoin/.bitcoin getindexinfo   # txindex synced: true
kubectl -n mempool logs deploy/mempool-backend --tail=50 | grep -E 'txindex|Access denied|stalled'          # nothing
kubectl -n mempool get deploy mempool-mysql -o jsonpath='{.spec.strategy.type}'                              # Recreate (after the out/ change)
kubectl -n mempool get pvc mempool-mysql-longhorn --show-labels                                               # backup labels
kubectl -n mempool get pods -o wide                                                                           # mysql and backend Running
```

Then open `http://192.168.1.193:8080` and check that recent blocks show up.

## Follow-ups

- [ ] Confirm `getindexinfo` shows `txindex` `synced: true` and the backend left the `980266` loop.
- [ ] Record how the Multi-Attach of 12-15 ended (`volumeattachments` output).
- [ ] Copy the k8s agent's `out/platform/mempool-db/` into the repo (`Recreate`, tolerations, PVC labels; the secret move to the overlay is already done in gitops `51b3827`), then update the [mempool-db README](https://github.com/HenriqueTaube/gitops/blob/master/platform/mempool-db/README.md).
- [x] `git rm apps/mempool/base/service-knots.yaml apps/mempool/base/endpoints-knots.yaml`. **Done** in gitops `51b3827` (2026-12-16), together with the secret move.
- [ ] Same `Recreate` + tolerations in `platform/forgejo-db` (backlog items 2 and 3).
- [ ] mempool-db requests/limits (measure with `kubectl top pod -n mempool`) and probes (`healthcheck.sh --connect --innodb_initialized`).
- [ ] NetworkPolicy: only `app: mempool-backend` reaches `mempool-mysql:3306`; only `electrs` and `mempool` reach `bitcoin-core:8332`.
- [ ] Fix the stale header comment in the bitcoin-core ConfigMap (`# Bitcoin Core 29.x`, the node runs 31.3).
- [x] Shut down / remove the Knots VM (`192.168.1.151`). **Done 2026-12-19** (`qm destroy 103`), see [Knots VM 103 destroyed](./knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).
