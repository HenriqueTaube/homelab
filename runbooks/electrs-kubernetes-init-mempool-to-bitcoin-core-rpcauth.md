# electrs — init: Electrum server in Kubernetes, mempool moved off Knots, one `rpcauth` user per client

> Follows [Bitcoin Core — init](./bitcoin-core-kubernetes-init-knots-vm-migration.md) (the node electrs indexes) and replaces the Knots-VM topology described in [Mempool — init](./mempool-kubernetes-init.md). The PVC shares the 2 TB SSD set up there. It has no backup because of [Longhorn backups failing — NFS full](./longhorn-backups-failing-nfs-full-bitcoin-core-volume.md). The memory caveats come from [worker-prox — Talos OOM / Proxmox balloon](./worker-prox-talos-oom-proxmox-balloon-bitcoin-core-pod-replaced.md). The `rpcauth` confusion in incident 3 below is a cousin of the `Invalid -rpcauth argument` incident in the Bitcoin Core init runbook.

## What happened

After the bitcoind IBD finished on 2026-12-13, the goal was to replace the old Knots VM (Proxmox, `192.168.1.151`) with services inside the cluster:

- **electrs** (romanz, "Electrum Rust Server") v0.12 against `apps/bitcoin-core`. It serves Electrum wallets on the LAN (Sparrow, Electrum) and works as the mempool backend, so address and balance lookups never leave the homelab.
- **mempool** pointed at `bitcoin-core` + `electrs` in the cluster instead of Knots.

To get there, bitcoin-core went from 29.5 to **31.3**, got `rest=1` (electrs 0.12 reads blocks over REST), and got **one `rpcauth` user per client** (`henrique`, `electrs`, `mempool`). The MetalLB pool grew from `.190–.195` to **`.189–.196`** so electrs could take `192.168.1.196`.

Along the way: a wrong value in the electrs secret (the `salt$hash` instead of the password) plus a TOML syntax error caused a CrashLoopBackOff; electrs crashed on `os error 99` (ephemeral ports exhausted); a mempool secret was pushed to GitHub **unencrypted** and had to be rotated; and a manual pod delete caused a RocksDB `LOCK` error.

**Status:** electrs running and building the initial index (height ~126000 at ~15:08 on 12-14). bitcoin-core 31.3 running with `rest=1` and 3 `rpcauth` users. mempool manifests fixed, but the app was **still commented out** at that point, waiting for the index to finish. **Update 2026-12-15:** mempool was turned on in `e3f6f20` (12-14) and needed `txindex=1` on bitcoin-core, see [Mempool — first day in-cluster](./mempool-in-cluster-txindex-db-password-rotation-multi-attach.md).

## Environment

| Item | Value |
|---|---|
| Repo | `github.com/HenriqueTaube/gitops`, branch `master`, applied by Flux |
| Node | `worker-prox` (Proxmox VM 108, 12 GB fixed RAM). Bitcoin workloads never run on `worker-rasp` |
| Disk | ~1.95 TB: two SSDs (CT1000BX500 1 TB + Kingston SA400 960 GB) joined on the Proxmox host, VM slot `scsi3`, Talos mount `/var/mnt/bitcoin`, Longhorn disk tag `bitcoin`, StorageClass `longhorn-bitcoin` (1 replica, `strict-local`, `Retain`) |
| bitcoin-core | `bitcoin/bitcoin:31.3`, PVC 1300Gi, Service `bitcoin-core.bitcoin-core.svc:8332` |
| electrs | `getumbrel/electrs:v0.12.0@sha256:83cb57d7b23f553b3bb858f47e784018a723993777508f2299dc07c2fccb9db0`, PVC `electrs-data` 150Gi, no backup |
| mempool | `192.168.1.191:3000/henrique/mempool-{backend,frontend}:v3.3.1` (arm64 only, `worker-rasp`), frontend LB `192.168.1.193:8080` |

Architecture after the change:

```
LAN wallets ──► 192.168.1.196:50001 (Service electrs-lan, MetalLB LoadBalancer)
                              │
mempool-backend ──► electrs.electrs.svc:50001 (ClusterIP)     metrics: electrs.electrs.svc:4224
                              │
                    Deployment electrs (worker-prox)
                    PVC electrs-data 150Gi, longhorn-bitcoin, /data/db
                              │  JSON-RPC (rpcauth "electrs") + REST (/rest/..., no auth)
                              ▼
                bitcoin-core.bitcoin-core.svc:8332 (ClusterIP)
mempool-backend ──► same port 8332 (rpcauth "mempool")
```

Since **0.12**, electrs **no longer uses P2P 8333**. It reads blocks over the bitcoind **REST API** (`bindex` crate) and uses JSON-RPC for everything else, both on port 8332.

MetalLB pool `homelab-pool` after `6df0ba0`:

| IP | Used by |
|---|---|
| .189 | free |
| .190 | grafana |
| .191 | forgejo |
| .192 | loki |
| .193 | mempool frontend (also in `apps/agente-ingles`, not deployed) |
| .194 | orcamentos `site-orcamentos` (also in `infrastructure/traefik`, not deployed) |
| .195 | wireguard |
| .196 | electrs (`electrs-lan`) |

Longhorn scheduling on the `bitcoin` disk:

| | Value |
|---|---|
| Scheduled | 1300Gi (bitcoin-core) + 150Gi (electrs) = 1450Gi |
| Limit | (StorageMaximum − Reserved) = ~1789Gi |
| Left to schedule | **~339Gi**, shared by both volumes. Growing the bitcoin-core PVC now competes with electrs |

## Timeline

Commit times are -03:00. electrs log times are UTC.

| Time (-03) | Event |
|---|---|
| 12-13 21:34 | `b399768`: bitcoind IBD 100% (height ~980141, `size_on_disk` ~900 GB). RPC moves to `rpcauth` + cookie |
| 12-14 09:21 | `6c2cbf8`: bitcoin-core 29.5 → **31.3**. Came up without problems |
| 12-14 morning | Longhorn disk math corrected (Diagnosis 1) |
| 12-14 10:20 | `1ee96fb`: `rest=1` + `rpcauth=electrs` + bitcoin-core `rollout restart`. REST HTTP 200, electrs login HTTP 200 (after Diagnosis 2) |
| 12-14 10:49 | `6df0ba0`: MetalLB pool `.189–.196` |
| 12-14 11:29 / 11:32 | `f3e6092` + `4f32bcb`: electrs in the repo and in the cluster list. PVC 150Gi `Bound` |
| 12-14 ~11:35–11:45 | CrashLoopBackOff: 401, TOML parse error, 401 again (Diagnosis 3). `dd4762b`, `0f6f5ba`: secrets fixed, passwords changed |
| 12-14 | electrs crashes with `os error 99` (Diagnosis 4). After 3 restarts it keeps indexing from height 95000 |
| 12-14 ~15:08 | Indexing, height ~126000 |
| 12-14 14:37 | `5572301`: mempool pointed at bitcoin-core/electrs, **secret in plain text** (Diagnosis 5) |
| 12-14 14:43 | `45fad4f`: history rewritten (`reset --soft` + force push). Secret encrypted, new passwords |
| 12-14 | bitcoin-core `rollout restart` for the new `rpcauth`. electrs restarts with the RocksDB LOCK error (Diagnosis 6) and recovers |
| 12-14 14:55 | `aa8736f`: mempool kustomizations fixed. Renders Secret, 2 Services, 2 Deployments |

## Symptoms

- electrs in `CrashLoopBackOff` with `bitcoind RPC polling failed` and HTTP **401**.
- Then: `invalid TOML value ... line 1 column 8`.
- electrs exits during the initial index:
  ```
  ERROR bindex::client] GET http://10.102.249.229:8332/rest/blockhashbyheight/0.bin failed:
  Io(Os { code: 99, kind: AddrNotAvailable, message: "Cannot assign requested address" })
  ```
- After a manual pod delete, the new pod crashes right away:
  ```
  RocksDB failed: IO error: While lock file: /data/db/bitcoin/LOCK: Resource temporarily unavailable
  ```
- On review, `apps/mempool/overlays/homelab/backend-secret.yaml` in `5572301` had no `sops:` block and no `ENC[...]`, and was already on GitHub.

## Diagnosis

### 1. "The `bitcoin` disk is full for Longhorn" — wrong math

Earlier research (and the 2026-11-09 summary) said 1300Gi was the largest schedulable size and nothing else would fit. That math had been done with the disk **empty**, treating the volume as if it already used its nominal size.

The real rules (Longhorn 1.11.1, `nodes-and-volumes/nodes/scheduling.md`):

1. `(StorageAvailable − ActualSize) > StorageMaximum × 25%`: real free space (volumes are thin) was ~950Gi against a minimum of ~455Gi.
2. `(Size + StorageScheduled) ≤ (StorageMaximum − Reserved) × 100%`: 1300 + 150 = 1450 ≤ 1789Gi.

The 150Gi PVC went `Bound`. No new StorageClass was needed. Check the numbers with:

```bash
kubectl -n longhorn-system get nodes.longhorn.io worker-prox \
  -o jsonpath='{range .status.diskStatus.*}{.diskPath}{"  max="}{.storageMaximum}{"  avail="}{.storageAvailable}{"  sched="}{.storageScheduled}{"\n"}{end}'
```

### 2. Login test returned 401, then 000 — red herring (test command, not the credential)

The `curl -u` password prompt got lost inside `kubectl run -it`. Joining the multi-line command into one line also left literal `\ ` in the arguments. Sending the credential over stdin avoids the prompt and keeps the password out of the shell history and the screen:

```bash
read -rs 'PW?electrs password: '; printf 'user = "electrs:%s"\n' "$PW" | \
  kubectl -n bitcoin-core run rpc-test --rm -i --restart=Never --image=curlimages/curl:8.16.0 -- \
  curl -s -K - --data-binary '{"jsonrpc":"1.0","id":"t","method":"getblockcount","params":[]}' http://bitcoin-core:8332/
```

### 3. electrs CrashLoopBackOff: 401, TOML error, 401 again — `salt$hash` used as the password

A script compared the HMAC of the two cluster secrets without printing anything except booleans and lengths. Result: 1 `rpcauth=electrs` line, **password of 97 characters**, match `False`. 97 = salt (32) + `$` + hash (64). The electrs `auth.toml` held **`salt$hash`**, the output of the generator, not the password.

**Root cause:** input and output of the `rpcauth` generator were mixed up. **The password is what you type into the generator.** It prints `rpcauth=user:salt$hash`, which goes into bitcoind. The client (electrs, mempool) gets the **plain-text password**. `openssl rand -hex 32` only suggests a random password.

Generator used (lines must start at column 0; pasted with indentation it gives `IndentationError`):

```bash
python3 -c '
import getpass, hashlib, hmac, secrets
user = input("user: "); pw = getpass.getpass("password (no #): ")
salt = secrets.token_hex(16)
print(f"rpcauth={user}:{salt}${hmac.new(salt.encode(), pw.encode(), hashlib.sha256).hexdigest()}")'
```

The password can't contain `#` (starts a comment in `bitcoin.conf`) or `"` (breaks the TOML string).

Second error, in the middle of the fix: `invalid TOML value ... line 1 column 8`. The value had no quotes. Correct form, inside the `|` block of `stringData`:

```toml
auth = "electrs:<PASSWORD>"
```

**Red herring:** the order of `clusters/homelab/apps/kustomization.yaml` (electrs listed before bitcoin-core) was suspected. It was moved anyway, but it wasn't the cause. Flux applies all resources of one Kustomization in a single batch, so the order in `resources:` doesn't matter. When order really matters, use `dependsOn` between Flux Kustomizations.

Fixed in `dd4762b` and `0f6f5ba` (passwords changed).

### 4. electrs exits with `os error 99` (AddrNotAvailable) — ephemeral ports exhausted

**The pod runs out of outbound ephemeral ports.** `bindex` in 0.12.0 opens a new TCP connection for every REST request, thousands of them. Each one sits ~60 s in `TIME_WAIT`. The default range `32768–60999` (~28k ports) runs out and `connect()` fails. `bindex` only retries on HTTP 503 or `ConnectionRefused`. On `EADDRNOTAVAIL` the process exits and the pod restarts.

Same report upstream: [romanz/electrs#1360](https://github.com/romanz/electrs/issues/1360) (0.12.0, remote bitcoind). The 0.12.1 release notes have "Update `bindex` to allow TCP ports reuse", which likely fixes it.

Impact is low: the index is persisted and each restart resumes (`height=95000 headers loaded`). The cost is the Kubernetes backoff (up to 5 min between tries). After 3 restarts it kept indexing.

### 5. mempool secret committed without encryption

When the secret was moved from `base/` to the overlay, the file was decrypted and **not encrypted again**. `5572301` (already pushed) had `core-rpc-password` and `database-password` in plain text.

A scan of every commit (`git rev-list --all`) found no other mempool secret without `sops:`. It did find `dd4762b` with `apps/electrs/overlays/homelab/secret.yaml` unencrypted. Going by its length, it held the old `salt$hash` from Diagnosis 3, not a password, and the electrs password was changed in `0f6f5ba`. It was left as is.

The force push doesn't fully remove the leak: GitHub keeps the old commit reachable by SHA for a while (only GitHub Support removes it for good), and Flux had already fetched that revision. **That's why rotating both passwords was mandatory**, not optional.

### 6. electrs: RocksDB `LOCK` — two electrs processes on the same index

**RWO limits a volume to one node, not one pod.** Two pods on `worker-prox` can mount the same volume, and RocksDB blocks the second one through its `LOCK` file. This happens when the pod is deleted by hand (for example `ctrl-d` in k9s): the ReplicaSet creates the new pod right away, while the old one still has up to 120 s to close RocksDB. With `rollout restart` and `strategy: Recreate`, the new pod is only created after the old one is gone.

Waiting for the old pod to finish was enough: the new one restarted on its own and took the lock. **Don't** use `--force --grace-period=0`: the process keeps running on the node, only the API object goes away.

## Fix

### bitcoin-core (`apps/bitcoin-core`) — applied

| Where | Change | Commit |
|---|---|---|
| `base/deployment.yaml` | `bitcoin/bitcoin:29.5` → `31.3` | `6c2cbf8` |
| `base/configmap.yaml` | `rest=1` | `1ee96fb` |
| `overlays/homelab/secret.yaml` (`rpcauth.conf`) | `rpcauth=electrs:...` and `rpcauth=mempool:...` next to `henrique` | `1ee96fb`, then `45fad4f` |

One `rpcauth` user per client so each password can be rotated alone, a leak stays contained to that client, the log shows who made each call, and per-user `rpcwhitelist` becomes possible later. Reusing `henrique` for mempool was considered and rejected. No `rpcwhitelist` yet: setting one blocks users without a whitelist by default, so it waits until the DEBUG log shows which methods electrs calls.

`rest=1` has **no authentication**. The only gate is `rpcallowip=10.0.0.0/8`. NetworkPolicy pending.

bitcoind only reads `bitcoin.conf` and the included `rpcauth.conf` at startup, so every `rpcauth` change needs:

```bash
kubectl -n bitcoin-core rollout restart deploy/bitcoin-core
# restarting bitcoind also drops electrs (it resumes); avoid it during the initial index
```

Rotating a client password:

1. Generate a new `rpcauth=<user>:...` line (Diagnosis 3) and replace it in `apps/bitcoin-core/overlays/homelab/secret.yaml`.
2. Put the plain-text password in the client secret (`apps/electrs/overlays/homelab/secret.yaml` or `apps/mempool/overlays/homelab/backend-secret.yaml`).
3. Encrypt and check both (see the mempool section below), push.
4. `rollout restart` bitcoin-core, then the client.

### MetalLB — applied

`infrastructure/metallb/overlays/homelab/pool.yaml` (`6df0ba0`): `192.168.1.190-192.168.1.195` → `192.168.1.189-192.168.1.196`.

### electrs (`apps/electrs`, new) — applied

| File | What it does |
|---|---|
| `base/namespace.yaml` | Namespace `electrs` (PodSecurity baseline) |
| `base/configmap.yaml` | `electrs-config`, `config.toml`, mounted at `/etc/electrs` (a default electrs config path, loaded automatically) |
| `base/pvc.yaml` | `electrs-data`, RWO, 150Gi |
| `base/deployment.yaml` | 1 replica, `Recreate`, `terminationGracePeriodSeconds: 120`, `args: --conf /etc/electrs-secret/auth.toml`, ports 50001 + 4224, TCP probes, requests 500m / 2Gi, no limits |
| `base/service.yaml` | `electrs` ClusterIP: 50001 + 4224 |
| `overlays/homelab/patch-deployment.yaml` | Image (tag + digest), `nodeSelector` worker-prox, hardened securityContext, volumes |
| `overlays/homelab/patch-pvc.yaml` | `longhorn-bitcoin` + no-backup labels (`recurring-job-group.longhorn.io/none`) |
| `overlays/homelab/service-lan.yaml` | `electrs-lan`, LoadBalancer `192.168.1.196`, only 50001, `allocateLoadBalancerNodePorts: false` |
| `overlays/homelab/secret.yaml` | `electrs-auth`, key `auth.toml` with `auth = "electrs:<PASSWORD>"` (SOPS) |

```toml
network = "bitcoin"
db_dir = "/data/db"
daemon_rpc_addr = "bitcoin-core.bitcoin-core.svc.cluster.local:8332"
electrum_rpc_addr = "0.0.0.0:50001"
monitoring_addr = "0.0.0.0:4224"
log_filters = "INFO"
db_parallelism = 2
```

Why it's built this way:

- **romanz/electrs 0.12**, not Blockstream/mempool electrs: personal server, small index (~60 GB). The Esplora forks have a much larger index and only make sense for a public explorer.
- **`getumbrel/electrs:v0.12.0` pinned by digest**: there's no official image and no own build was wanted. Umbrel builds the romanz tag and publishes amd64 + arm64. Checked with `docker inspect`: `User=electrs` (UID 1000), `Entrypoint=[electrs]`.
- **`auth` in a Secret mounted as a TOML file + `--conf`**: electrs only accepts `auth` in a config file, not env or args.
- **`db_dir = "/data/db"`**: `db_dir` must be empty or electrs-owned, and a fresh ext4 volume has `lost+found` at its root.
- **150Gi, no backup**: final index ~7% of `blocks/` (~60–65 GB), peak ~14% (~125 GB) before the final compaction. Rebuildable from bitcoind, and it wouldn't fit on the NFS.
- **TCP probes** (readiness 50001, liveness 4224): both ports open **before** the index is ready. A probe that depended on the index would kill the pod for hours.
- **No tolerations**: the volume is `strict-local` on worker-prox, so the pod has nowhere else to go.
- **Two Services**: metrics stay inside the cluster. Wallets use `192.168.1.196:50001` plain TCP (`:t`). TLS (50002) is out of scope.

Line added in `clusters/homelab/apps/kustomization.yaml`, after bitcoin-core:

```yaml
  - ../../../apps/electrs/overlays/homelab
```

Restart electrs the right way, always:

```bash
kubectl -n electrs rollout restart deploy/electrs   # never delete the pod by hand (Diagnosis 6)
```

**Not applied (recommended if `os error 99` keeps happening):**

- Pod sysctl in `overlays/homelab/patch-deployment.yaml`: `net.ipv4.ip_local_port_range: "1024 65535"`. It's a "safe" sysctl, allowed by PodSecurity baseline/restricted and scoped to the pod network namespace. `net.ipv4.tcp_fin_timeout` is also safe (since 1.29). `tcp_tw_reuse` is **not** safe and would be rejected.
- Higher `rpcmaxconnections` on bitcoind (default 16), the workaround from the upstream issue.
- Definitive fix: image **v0.12.1** when Umbrel publishes it (no reindex needed).

### mempool (`apps/mempool`) — manifests fixed, turned on in `e3f6f20`

Commits `45fad4f` and `aa8736f`:

| Before | After |
|---|---|
| `CORE_RPC_HOST: knots` (Service + manual Endpoints to `192.168.1.151`) | `bitcoin-core.bitcoin-core.svc.cluster.local` |
| `ELECTRUM_HOST: knots` | `electrs.electrs.svc.cluster.local` |
| `base/namespace.yaml` (namespace `mempool` also declared in `platform/mempool-db`) | Removed. `platform/mempool-db` creates the namespace |
| `base/backend-secret.yaml` | Moved to `overlays/homelab/backend-secret.yaml`, under `resources:`, new passwords (SOPS) |
| `base/kustomization.yaml` with namespace, secret and Knots | Only backend + frontend Deployments and Services |

Unchanged: `CORE_RPC_USERNAME: mempool`, `MEMPOOL_BACKEND: electrum`, `ELECTRUM_PORT: 50001`, `ELECTRUM_TLS_ENABLED: false`.

- **Namespace removed from `apps/mempool`**: two Flux Kustomizations with `prune: true` declared the same Namespace. Commenting out the app line could have made Flux prune the namespace **with the MariaDB inside**.
- **Secret in `resources:`, not `patches:`**: there's no target in the base, so kustomize fails as a patch.
- **Turn it on only after the electrs index**: 50001 opens before the index is ready, so mempool would connect to a server that is still indexing.

Leak response for the plain-text secret (Diagnosis 5):

```bash
# 1. new rpcauth=mempool line in the bitcoin-core secret + new DB password in the mempool secret
# 2. encrypt and check
sops --encrypt --in-place apps/mempool/overlays/homelab/backend-secret.yaml
grep -c '^sops:' apps/mempool/overlays/homelab/backend-secret.yaml   # must be 1
grep -c 'ENC\[' apps/mempool/overlays/homelab/backend-secret.yaml    # > 0
# 3. drop the bad commit (it was HEAD, plus a local "test" commit on top) and force push
git reset --soft HEAD~2        # changes stay staged
git commit
git push --force-with-lease origin master
```

`reset --soft` ended up running 3 times, so 6 commits were squashed into one (`45fad4f`) without losing changes.

MariaDB only reads its password on first init. If the DB password changed, apply it in the database too:

```bash
kubectl -n mempool exec -it deploy/mempool-mysql -- mariadb -u root -p
# ALTER USER 'mempool'@'%' IDENTIFIED BY '<NEW_PASSWORD>';
```

### Verification

```bash
# electrs
kubectl -n electrs get pods,pvc,svc -o wide               # 1 pod Running, PVC Bound, electrs-lan on 192.168.1.196
kubectl -n electrs logs -f deploy/electrs | grep -E 'indexed|compaction|ERROR'
#   "bindex::chain ... height=N: indexed 1000 blocks"  = indexing
#   "bindex::db] started auto compactions"              = initial index done
kubectl -n bitcoin-core exec deploy/bitcoin-core -- bitcoin-cli getblockcount   # compare with the log height
kubectl top pod -n electrs                                # memory (no limit)
echo '{"jsonrpc":"2.0","method":"server.version","params":["","1.4"],"id":0}' | nc 192.168.1.196 50001
#   {"id":0,"jsonrpc":"2.0","result":["electrs 0.12.0","1.4"]}

# bitcoin-core REST (no auth)
kubectl -n bitcoin-core run rest-test --rm -it --restart=Never --image=curlimages/curl:8.16.0 -- \
  curl -s -o /dev/null -w '%{http_code}\n' http://bitcoin-core:8332/rest/chaininfo.json   # 200
# per-user login: the stdin command from Diagnosis 2, with electrs or mempool

# mempool, before turning it on
kubectl kustomize apps/mempool/overlays/homelab | grep '^kind:'   # Secret, Service x2, Deployment x2
grep -c '^sops:' apps/mempool/overlays/homelab/backend-secret.yaml # 1
```

Initial index estimate: old blocks go fast (~0.3–0.5 s per 1000 blocks). From block 600k on they're ~1.8 MB each and upstream docs say ~9 s per 1000 blocks. Expect **a few hours** in total.

## Follow-ups

- [ ] Watch the initial index until `started auto compactions`. Watch restarts (`os error 99`) and memory (no limit, 12 GB VM, Talos OOM history).
- [ ] If `os error 99` keeps happening: `net.ipv4.ip_local_port_range` sysctl in the electrs `patch-deployment.yaml`. Move to v0.12.1 when Umbrel publishes it.
- [ ] Test `server.version` on `192.168.1.196:50001` and connect Sparrow (`:t`).
- [ ] Pin `volumeName` in `apps/electrs/overlays/homelab/patch-pvc.yaml` (`kubectl -n electrs get pvc electrs-data -o jsonpath='{.spec.volumeName}'`), so a recreated PVC doesn't come back empty (lesson from 2026-11-10).
- [x] (Turned on in `e3f6f20`; `txindex` and password rotation on 12-15, see [Mempool — first day in-cluster](./mempool-in-cluster-txindex-db-password-rotation-multi-attach.md).) mempool: test the `mempool` RPC login, run `ALTER USER` if the DB password changed, uncomment `- ../../../apps/mempool/overlays/homelab` **after the index**, watch `kubectl -n mempool logs -f deploy/mempool-backend`, open `http://192.168.1.193:8080`.
- [x] Delete `apps/mempool/base/service-knots.yaml` and `endpoints-knots.yaml`. **Done** in gitops `51b3827` (2026-12-16).
- [ ] Update the LoadBalancer IP table in the k8s agent `CLAUDE.md` (pool `.189–.196`, `.196` = electrs, `.189` free).
- [ ] NetworkPolicy in `bitcoin-core`: allow 8332 only from `electrs` and `mempool` (REST has no auth).
- [ ] Per-user `rpcwhitelist` + `rpcwhitelistdefault=0`, after seeing the methods in the DEBUG log.
- [ ] electrs metrics `:4224` in Alloy/Grafana (`index_height`).
- [ ] TLS 50002 via Traefik `IngressRouteTCP`, only if a wallet requires it.
- [ ] mempool backlog: probes, resources, securityContext, `Recreate` and backup label on the `mempool-mysql` PVC (`Recreate` and labels written in the k8s agent's `out/` on 12-15, not committed), multi-arch images.
- [ ] Pre-commit hook that blocks `*secret*.yaml` without `sops:`.
- [x] Shut down / remove the Knots VM (`192.168.1.151`) once mempool is stable in the cluster. **Done 2026-12-19** (`qm destroy 103`), see [Knots VM 103 destroyed](./knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).
