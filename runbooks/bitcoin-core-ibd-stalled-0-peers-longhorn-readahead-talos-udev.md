# Bitcoin Core — IBD almost stopped with 0 peers — 8 MB readahead on the Longhorn iSCSI device, fixed with a Talos udev rule on worker-prox

> Third bitcoin-core incident on this volume. Setup in [Bitcoin Core — init](./bitcoin-core-kubernetes-init-knots-vm-migration.md); the Talos OOM controller killing Longhorn and the PVC re-bind in [Bitcoin Core — `Input/output error` during IBD](./bitcoin-core-io-error-talos-oom-longhorn-pvc-recreated-empty.md). The chain volume was also taken out of Longhorn backups in [Longhorn — backups failing, NFS full](./longhorn-backups-failing-nfs-full-bitcoin-core-volume.md).

## What happened

Around block **~811,200** (October 2023) the IBD slowed to **1 block every 1–3 min**, the node had **0 peers**, and `getblockchaininfo` hung. No error in the log. Every restart made it go *back* a few dozen blocks.

The kernel on `worker-prox` had given the Longhorn iSCSI device for the PVC a **readahead of 8 MB** (`read_ahead_kb=8192`). LevelDB reads the chainstate through `mmap`, so every small UTXO lookup became a page fault that the kernel filled with up to 8 MB of readahead. The disk sat at ~98% busy just reading — **~5,600× read amplification**. The `b-initload` thread held `cs_main` while waiting on that I/O, and opening a peer connection also needs `cs_main`, so **no peer could connect**. 0 peers was a consequence, not the cause.

Setting the device's readahead to 128 KB and restarting bitcoind brought it to **1 block every 1–10 s**. Made permanent with a **udev rule in the Talos machine config** of `worker-prox`, matching only Longhorn devices.

**Root cause:** `read_ahead_kb=8192` on the Longhorn iSCSI block device (set by the node's kernel, not by bitcoind or Longhorn config), amplifying LevelDB's random mmap reads. Why it only hurt from ~811k on is a **hypothesis** (see [Diagnosis 5](#5-why-it-was-fine-until-811k--hypothesis)).

**Status: solved.** Readahead 128, udev rule applied (confirmed by me, file content not re-checked against the repo). Still to confirm: the rule applies on a real volume re-attach, and peers came back (see [Follow-ups](#follow-ups)).

## Environment

| Item | Value |
|---|---|
| App | `apps/bitcoin-core` — namespace `bitcoin-core`, Deployment `bitcoin-core`, PVC `bitcoin-core-data` |
| Node | `worker-prox` — VM on Proxmox, `192.168.1.152`, Talos v1.12.6, 6 vCPU |
| Volume | Longhorn, 1300Gi, 1 replica, StorageClass `longhorn-bitcoin` (strict-local), engine v1 / iSCSI. On the node: `/dev/sde`, vendor `IET`, model `VIRTUAL-DISK`, 2726297600 sectors (≈ 1.40 TB) |
| Physical disk | 2 TB SSD, `sdc` in the VM (`/var/mnt/bitcoin`) |
| bitcoind | v29.5, `dbcache=1500` (3000 also tested), `maxmempool=300`, `maxconnections=40`, no inbound. Container 4Gi request / 5Gi limit |

I/O path — `read_ahead_kb` lives on `sde`, in the **node's** kernel:

```
bitcoind (LevelDB, mmap) → ext4 in the PVC → /dev/sde (iSCSI, read_ahead_kb HERE)
  → Longhorn engine → replica on /var/mnt/bitcoin → physical SSD (sdc)
```

## Symptoms

- bitcoind log stops moving, sync stuck near **~811,200**. No errors.
- **1 block every 1–3 min**, `cache=` in `UpdateTip` growing slowly.
- `getconnectioncount` = **0**, `getpeerinfo` = `[]`.
- `getblockchaininfo` / `getnetworkinfo` **hang** (timeout). `getconnectioncount`, `getpeerinfo`, `getaddrmaninfo` answer.
- Every restart **goes back in height** (reached 811210, reloaded at 811176).

Startup log (pod `bitcoin-core-57dbc65645-gdtf9`):

```
2026-12-07T13:02:09Z LoadBlockIndexDB: last block file info: CBlockFileInfo(blocks=49, size=95139009, heights=811431...811479, ...)
2026-12-07T13:02:11Z Loaded best chain: hashBestChain=...f560ba height=811176 date=2023-10-08T05:16:40Z progress=0.637080
2026-12-07T13:02:26Z initload thread start
2026-12-07T13:05:30Z UpdateTip: ... height=811177 ... cache=1.9MiB
```

Blocks were downloaded up to 811479, chainstate only at 811176. `initload` had ~300 blocks to connect and took **3 min for the first one**.

## Timeline

> UTC.

| When | Event |
|---|---|
| until 2026-12-04 | IBD running normally on Longhorn since ~297k |
| 12-04 20:42 → 12-05 17:08 | Talos OOM controller fires 6× on `worker-prox`; iSCSI volumes drop at 16:05 and 16:32 on 12-05 |
| 12-05 | Sync stuck at ~811k, 0 peers. Threads, diskstats collected; network, CPU, addrman ruled out |
| 12-05 | Bitcoin Core issues: `cs_main` held by block loading blocks new connections |
| 12-07 13:02 | Restart: back to 811176 (progress lost). First block takes 3 min |
| 12-07 ~13:2x | `/proc/1/io`: ~1.9 MB requested vs ~10.4 GB read from disk. `sde` `read_ahead_kb` = 8192 |
| 12-07 ~13:4x | Readahead set live to 128. No effect (files already open) |
| 12-07 13:59 | Pod restarted with 128 → 1 block every 1–10 s |
| 12-07 later | udev rule applied in Talos machine config |

## Diagnosis

### 1. 0 peers — consequence, not cause

Thread states of bitcoind (`/proc/1/task/*/stat` + `wchan`):

- `b-initload` = **D** in `folio_wait_bit_common` (waiting for a page from disk)
- `b-opencon`, `b-msghand`, `b-addcon`, `b-scheduler` = S in `futex_do_wait` (waiting on a lock)

`b-initload` (ActivateBestChain on already-downloaded blocks) holds `cs_main` while waiting on I/O. Opening a connection calls `InitializeNode`, which also needs `cs_main`, so no connection is ever created. RPCs that take `cs_main` hang for the same reason. Known Bitcoin Core behavior (issues [#8117](https://mirror.b10c.me/bitcoin-bitcoin/8117/), [#7001](https://mirror.b10c.me/bitcoin-bitcoin/7001/), [#5851](https://mirror.b10c.me/bitcoin-bitcoin/5851/)).

**Red herrings, ruled out:** network/egress (connects to `seed.bitcoin.sipa.be:8333`, no NetworkPolicy), empty addrman (65,769 addresses), CPU (`cpu.pressure` = 0), failing SSD (delivers ~244 MB/s).

### 2. Disk saturated with reads only

`worker-prox` `diskstats`, 2 samples 30 s apart (12-05):

| Device | Read in 30 s | Avg request size | Util |
|---|---|---|---|
| `sdc` (physical SSD) | 7.3 GB (~244 MB/s) | ~211 KB | ~61% |
| `sde` (Longhorn volume) | 7.3 GB (~244 MB/s) | **~479 KB** | **~98%** |

Writes ≈ 0. A node connecting 1 block/min doesn't need 244 MB/s of reads.

### 3. Amplification measured in the process

```bash
kubectl -n bitcoin-core exec deploy/bitcoin-core -- cat /proc/1/io   # twice, ~30 s apart
```

| Field | Sample 1 | Sample 2 | Delta |
|---|---|---|---|
| `rchar` (what bitcoind asked for via `read()`) | 25,969,921 | 27,826,568 | **~1.9 MB** |
| `read_bytes` (what came off the disk) | 53,583,794,176 | 63,959,306,240 | **~10.4 GB** |

~5,600×. The reads don't come from `read()` — they come from **mmap page faults** in LevelDB, which the kernel fills with readahead. `read_bytes` ≫ `rchar` is the quickest way to prove readahead/mmap amplification.

### 4. The cause — `read_ahead_kb`

```bash
talosctl -n 192.168.1.152 read /sys/block/sde/size                   # 2726297600 → the 1.4 TB volume
talosctl -n 192.168.1.152 read /sys/block/sde/queue/read_ahead_kb    # 8192
talosctl -n 192.168.1.152 read /sys/block/sdc/queue/read_ahead_kb    # 128
talosctl -n 192.168.1.152 read /sys/block/sde/device/vendor          # IET
talosctl -n 192.168.1.152 read /sys/block/sde/device/model           # VIRTUAL-DISK
```

The value isn't from bitcoind and isn't a Longhorn setting. It's a **Linux kernel parameter on the node** for the block device that Longhorn's iSCSI creates. The kernel picked 8192 for it — probably derived from the I/O size the iSCSI target advertises, **not confirmed**. The physical SSD stayed at the default 128.

### 5. Why it was fine until ~811k — hypothesis

The IBD ran on this same volume since ~297k (2026-11-10), so the 8 MB readahead was always there. **Not proven**, but consistent with the numbers:

- While the chainstate fit in the container's page cache (5Gi limit minus `dbcache` and bitcoind itself ≈ 2–3 GiB), almost every read came from RAM and readahead didn't matter.
- In 2023 (inscriptions) the UTXO set grew fast and the chainstate outgrew memory. From then on every miss pulls up to 8 MB, evicting useful pages — a **threshold** effect, not gradual.
- Same period: Talos OOM controller triggers (12-04/05), Proxmox balloon, and restarts wiping the cache.

## Fix

### 1. Live test — proved the cause

Set readahead to 128 on the running node (not persistent, RAM only):

```bash
# must be kube-system: the default namespace has PodSecurity baseline and refuses a privileged pod
kubectl debug node/worker-prox -n kube-system -it --profile=sysadmin --image=busybox -- \
  sh -c 'echo 128 > /sys/block/sde/queue/read_ahead_kb; cat /sys/block/sde/queue/read_ahead_kb'
# clean up afterwards
kubectl -n kube-system delete pod node-debugger-worker-prox-<suffix>
```

- `couldn't attach to pod ... falling back to streaming logs` is harmless.
- **Without restarting bitcoind, nothing changed** (`read_bytes` still ~8 GB per 30 s). The kernel takes a file's readahead **when the file is opened**, and LevelDB already had the chainstate files open/mapped with the old value.

Restarted the pod with the device already at 128 (pod `bitcoin-core-57dbc65645-ftzwb`):

```
2026-12-07T13:59:18Z nBestHeight = 811200
2026-12-07T13:59:21Z UpdateTip: ... height=811201 ...
2026-12-07T13:59:30Z UpdateTip: ... height=811202 ...
...
2026-12-07T14:01:43Z UpdateTip: ... height=811228 ...
```

**28 blocks in ~2.5 min** (before: 1 block per 1–3 min). Readahead was the only change.

To revert the test: `echo 8192 > /sys/block/sde/queue/read_ahead_kb` through the same `kubectl debug`.

### 2. Permanent — udev rule in the Talos machine config (applied)

The live value **doesn't survive**: on any re-attach (pod moves, Longhorn detach/attach, reboot) the kernel creates a new device — sometimes under another name, `sdf`… — back at 8192. So the fix goes in the **Talos machine config**, not in the bitcoin or Longhorn YAML.

`~/gitops/bootstrap/talos/clusterconfig/readahead-longhorn.yaml`:

```yaml
machine:
  udev:
    rules:
      - ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="sd*", ATTRS{vendor}=="IET*", ATTRS{model}=="VIRTUAL-DISK*", ATTR{queue/read_ahead_kb}="128"
```

- Matches only Longhorn disks (`IET` / `VIRTUAL-DISK`). The vendor string has trailing spaces, hence the `*`. Physical SSD and other disks are untouched.
- Applies to every Longhorn volume on the node. For the other apps 128 is the kernel's normal default.

```bash
talosctl -n 192.168.1.152 patch mc --patch @readahead-longhorn.yaml --dry-run   # check the diff and whether it needs a reboot
talosctl -n 192.168.1.152 patch mc --patch @readahead-longhorn.yaml
```

If the dry-run shows other changes besides the rule, the local config file is out of date — apply only the patch, as above.

The YAML above is the patch agreed during the session. I confirmed it was applied; the content of the final file in the repo was **not re-checked**.

### Verification

```bash
# readahead of the Longhorn devices (find the bitcoin one by vendor IET and size 2726297600)
for d in sda sdb sdc sdd sde sdf sdg; do
  v=$(talosctl -n 192.168.1.152 read /sys/block/$d/device/vendor 2>/dev/null) || continue
  echo "$d vendor=$v size=$(talosctl -n 192.168.1.152 read /sys/block/$d/size) ra=$(talosctl -n 192.168.1.152 read /sys/block/$d/queue/read_ahead_kb)"
done
# expected: IET devices with ra=128

# udev rule present in the machine config
talosctl -n 192.168.1.152 get machineconfig -o yaml | grep -A2 udev

# amplification: read_bytes should grow on the order of rchar, not GBs per 30 s
kubectl -n bitcoin-core exec deploy/bitcoin-core -- cat /proc/1/io

# block rate
kubectl -n bitcoin-core logs deploy/bitcoin-core --since=5m | grep -c UpdateTip

# peers (come back once initload gets past the already-downloaded blocks, ~811479)
btc getconnectioncount
```

## Side issues found

### `bitcoin-cli` can't find the RPC credentials — open

```
error: Could not locate RPC credentials. No authentication cookie could be found, and RPC password is not set.
```

- `bitcoin.conf` has `includeconf=/etc/bitcoin-secret/rpcauth.conf` and the server works, but `bitcoin-cli -conf=/etc/bitcoin/bitcoin.conf` doesn't apply the `includeconf`. **Cause not found.** The file is readable by `uid=101(bitcoin)`, no `\r`.
- The `rpcpassword` line in the secret had 2 leading spaces (bad indentation in the secret YAML). Fixed.
- Workaround — reads user/password from the secret inside the pod, password never shows in the terminal:
  ```bash
  btc() {
    kubectl -n bitcoin-core exec deploy/bitcoin-core -- sh -c 'F=/etc/bitcoin-secret/rpcauth.conf; U=$(sed -n "s/^[[:space:]]*rpcuser=//p" $F); P=$(sed -n "s/^[[:space:]]*rpcpassword=//p" $F); exec bitcoin-cli -rpcuser="$U" -rpcpassword="$P" "$@"' _ "$@"
  }
  btc getconnectioncount
  ```
- `ThreadRPCServer incorrect password attempt from 127.0.0.1` in the log came from a command that broke across lines when pasted — not a server problem. **Red herring.**

### Restarts lose progress

- The effective grace period wasn't enough for bitcoind to flush `dbcache` with a slow disk → SIGKILL → back dozens of blocks. The [init runbook](./bitcoin-core-kubernetes-init-knots-vm-migration.md) set `terminationGracePeriodSeconds: 300`; recommended now: **900**. Not applied yet.
- To restart only the process without Kubernetes killing it: `btc stop` (the container restarts in the same pod, volume stays attached).

### Node memory — balloon suspected

- `talosctl memory` shows **~9.6 GiB** on `worker-prox`, while Kubernetes sees **16 GB** capacity. Likely the Proxmox balloon, **not confirmed**.
- So `dbcache=3000` with a 5Gi limit is risky: a container OOMKill throws away progress, and the Talos OOM controller already took Longhorn down before ([2026-11-10](./bitcoin-core-io-error-talos-oom-longhorn-pvc-recreated-empty.md)).

## Follow-ups

- [ ] Confirm the udev rule works on a **real volume re-attach** (new device comes up with 128).
- [ ] Re-check `readahead-longhorn.yaml` in the `gitops` repo matches the rule above.
- [ ] Measure `/proc/1/io` after the fix to record the "after".
- [ ] Confirm peers came back after `initload` finished.
- [ ] `terminationGracePeriodSeconds: 900` in the Deployment.
- [ ] Decide `dbcache` (1500 vs 3000) and memory limit; first sort out the Proxmox balloon (9.6 GiB real vs 16 GB in Kubernetes).
- [ ] Find out why `bitcoin-cli` doesn't apply `includeconf`.
- [ ] Optional: check whether the chainstate is in the old format (`ls chainstate/*.ldb | wc -l`; thousands of ~2 MB files → consider `-forcecompactdb`, issue [#35457](https://mirror.b10c.me/bitcoin-bitcoin/35457/)).
- [ ] Optional: find where the 8192 comes from (`talosctl -n 192.168.1.152 read /sys/block/sde/queue/optimal_io_size`).
- [ ] Other database volumes on Longhorn (Postgres, MySQL) get the same rule now on `worker-prox`; consider applying it to `worker-rasp` too.
