# worker-prox — Talos OOM controller killing Longhorn, Cilium and MetalLB — Proxmox ballooning shrank the VM under the kubelet

> Same mechanism as [Bitcoin Core — `Input/output error` during IBD](./bitcoin-core-io-error-talos-oom-longhorn-pvc-recreated-empty.md) (2026-11-10): the Talos OOM controller kills the Longhorn instance-manager and the bitcoin-core volume drops. That time the fix was "more RAM" (12 → 16 GB). This runbook finds why that didn't hold: the 16 GB had a **balloon**. The [readahead runbook](./bitcoin-core-ibd-stalled-0-peers-longhorn-readahead-talos-udev.md) already flagged the mismatch (9.6 GiB real vs 16 GB in Kubernetes) as "balloon suspected".

## What happened

The `bitcoin-core` pod looked like it kept restarting: short age, `RESTARTS 0`. It wasn't restarting — **the whole pod was being deleted and recreated**.

VM 108 (`worker-prox`) had `memory: 16032` with `balloon: 10032`. Whenever the Proxmox host went above ~80% RAM, auto-ballooning took memory back from the VM, down to ~9.4 GiB. The kubelet only reads memory capacity at boot, so it kept scheduling as if the node had 11.1 GiB (limits summed to 105%). Memory pressure (PSI) triggered the Talos OOM controller, which by default **spares pods with a memory limit and kills pods without one**. bitcoind (5Gi limit), the biggest consumer, survived; the infrastructure it depends on died: Longhorn `instance-manager` and `longhorn-manager`, `cilium`, `metallb-speaker`. With the instance-manager gone the bitcoin volume went `DetachedUnexpectedly`, and Longhorn deleted the bitcoin pod so it could be re-mounted.

Fixed in Proxmox: VM 108 with **12 GB fixed, no balloon**, and a VM reboot so the kubelet reads the real capacity.

**Root cause:** Proxmox memory ballooning on a Kubernetes node. The kubelet doesn't track the balloon, the node ran out of real memory, and the Talos OOM controller killed the limit-less infrastructure pods.

**Status: fix applied 2026-12-10.** bitcoind kept syncing without restarting (confirmed by me). Confirming zero OOM controller triggers over the next days is still pending (see [Follow-ups](#follow-ups)).

## Environment

| Item | Before | After |
|---|---|---|
| VM 108 (`worker-prox`) `memory` | 16032 MB | 12 GB |
| VM 108 `balloon` (minimum) | 10032 MB | removed (no balloon) |
| RAM seen by Talos (`MemTotal`) | 9854844 kB (~9.4 GiB) — VM at balloon minimum | ~12 GB fixed |
| Proxmox host `server` | 18.94 of 23.37 GiB (81%) | 20.96 of 23.37 GiB (89.7%), swap 543 MiB |

- Node: `worker-prox`, Talos v1.12.6, `192.168.1.152`. Longhorn v1.11.1, Cilium, MetalLB, `apps/bitcoin-core`.
- bitcoin-core volume: `pvc-864ed79b-987f-4ce2-afa8-911a12e480f5`, 1.40 TB, 1 replica.

Failure chain:

```
Proxmox host > ~80% RAM
  └─► auto-ballooning reclaims VM 108 RAM down to the minimum (10032 MB)
       └─► kubelet still believes 11.1 GiB (capacity read at boot) and overcommits the node
            └─► memory pressure (PSI memory full avg10 > 12)
                 └─► Talos OOM controller SIGKILLs cgroups of pods WITHOUT a memory limit
                      ├─ instance-manager (Longhorn)  → engine of the bitcoin volume dies
                      ├─ longhorn-manager
                      ├─ cilium (node networking)
                      └─ metallb-speaker
                           └─► Longhorn: volume DetachedUnexpectedly → deletes the bitcoin pod
                                └─► ReplicaSet creates a new pod (RESTARTS 0); bitcoind loses
                                    the unflushed UTXO cache
```

How the Talos OOM controller decides (new in Talos 1.12, on by default — `configure-your-talos-cluster/system-configuration/oom.mdx`):

- Trigger: `memory_full_avg10 > 12.0 && d_memory_full_avg10 > 0.0 && time_since_trigger > duration("500ms")`
- Victim: `memory_max.hasValue() ? 0.0 : {Besteffort: 1.0, Burstable: 0.5, Guaranteed: 0.0, ...}[class] * memory_current` → **a pod with a memory limit scores 0 and is protected.**

## Symptoms

- `bitcoin-core` pod with a short age (73m) and `RESTARTS 0` — looks like restarts, is pod replacement.
- `longhorn-manager-lcs64` on worker-prox at **172 restarts** (worker-rasp's `longhorn-manager-grkcz`: 23).
- Node `Ready`, **no `MemoryPressure`** — the kubelet never noticed.
- `talosctl dmesg`: `[talos] OOM controller triggered` / `Sending SIGKILL to cgroup`, iSCSI `detected conn error`, `EXT4-fs ... Remounting filesystem read-only`.

## Timeline

> UTC.

| When | Event |
|---|---|
| 2026-12-08 ~12:45 | Last state transition of worker-prox (`engine-image`, `csi-plugin`, `longhorn-ui` restarted "47h" before the diagnosis) — the node reboot of the [readahead fix](./bitcoin-core-ibd-stalled-0-peers-longhorn-readahead-talos-udev.md) is the likely match, **not confirmed** |
| 2026-12-09 12:26:34 | Kernel memcg OOM in the bitcoind container: `anon-rss:4902072kB`, hit the 5Gi limit |
| 2026-12-09 18:05:43 | Another kernel OOM in bitcoind: `anon-rss:4882464kB` |
| 2026-12-09 ~18:40 | ReplicaSet `bitcoin-core-6d674cb76` created (Deployment revision 2) |
| 2026-12-10 10:22:54 | `longhorn-manager` loses the connection to the `instance-manager` (`EOF`) |
| 2026-12-10 10:22:55 | Both containers of `longhorn-manager-lcs64` end with `exit 137` |
| 2026-12-10 10:22:57–59 | Talos OOM controller fires 4× and kills 4 cgroups: instance-manager, longhorn-manager, cilium, metallb-speaker |
| 2026-12-10 10:23:09 | Volume `pvc-864ed79b...` `DetachedUnexpectedly`, robustness `faulted`. instance-manager recreated |
| 2026-12-10 10:24:21 | Longhorn deletes the bitcoin pod; `bitcoin-core-6d674cb76-l5zz2` is born |
| 2026-12-10 10:24:22–33 | iSCSI block device of the volume (`sdg`) goes offline, ext4 aborts the journal, volume comes back as `sde` (1.40 TB) |
| 2026-12-10 10:24:39 | bitcoind loads the chain at height 853028, verifies the last 6 blocks without error |
| 2026-12-10 ~11:40 | I notice the pod "restarting" and start the diagnosis |
| 2026-12-10 | Proxmox: VM 108 at 12 GB fixed, no balloon, VM rebooted |

## Diagnosis

### 1. Pod replacement — not a restart, not a rollout

```bash
kubectl -n bitcoin-core get pods,rs -o wide
kubectl -n bitcoin-core get events
```
```
pod/bitcoin-core-6d674cb76-l5zz2   1/1   Running   0   75m   10.244.1.52   worker-prox
replicaset.apps/bitcoin-core-57dbc65645   0   0   0   2d22h
replicaset.apps/bitcoin-core-6d674cb76    1   1   1   17h
No resources found in bitcoin-core namespace.
```

ReplicaSet 17h old, pod 75m old, no `Evicted` pod. Events had already expired (TTL ~1h), so late diagnosis has to rely on `lastState`, `--previous`, longhorn-manager logs and `dmesg`.

### 2. Longhorn on worker-prox restarted at the same time

```bash
kubectl -n longhorn-system get pods -o wide --field-selector spec.nodeName=worker-prox
kubectl -n longhorn-system get pod longhorn-manager-lcs64 -o jsonpath='{range .status.containerStatuses[*]}{.name} | {.lastState.terminated.reason} | exit {.lastState.terminated.exitCode} | {.lastState.terminated.finishedAt}{"\n"}{end}'
```
```
engine-image-ei-75a03ec3-xq8z6                      1/1  Running  30 (47h ago)    226d
instance-manager-e33dd408aedcab042a9f7fd54af98aa7   1/1  Running  0               83m
longhorn-manager-lcs64                              2/2  Running  172 (83m ago)   226d

longhorn-manager | Error | exit 137 | 2026-12-10T10:22:55Z
pre-pull-share-manager-image | Error | exit 137 | 2026-12-10T10:22:55Z
```

`exit 137` = SIGKILL.

### 3. longhorn-manager log — engine died, volume faulted

```bash
# --tail=-1 is required: with -l, kubectl logs shows only the last 10 lines per pod
kubectl -n longhorn-system logs -l app=longhorn-manager -c longhorn-manager --tail=-1 | grep -E 'e33dd408|864ed79b'
```
```
10:22:54 level=error msg="Failed to receive next item in instance watch" ... error="rpc error: code = Unavailable desc = error reading from server: EOF" instance manager=instance-manager-e33dd408aedcab042a9f7fd54af98aa7 node=worker-prox
10:23:08 level=warning msg="Instance manager pod instance-manager-e33dd408... is in phase Failed, updating the instance manager state from running to error"
10:23:08 level=warning msg="Instance manager pod instance-manager-e33dd408... is deleted or not running, recreating the pod"
10:23:09 level=info msg="Instance pvc-864ed79b-987f-4ce2-afa8-911a12e480f5-e-0 state is updated from running to error"
10:23:09 level=warning msg="Engine of volume dead unexpectedly, setting v.Status.Robustness to faulted" ... volume=pvc-864ed79b-987f-4ce2-afa8-911a12e480f5
10:23:09 ... reason: 'DetachedUnexpectedly' Engine of volume pvc-864ed79b-987f-4ce2-afa8-911a12e480f5 dead unexpectedly
```

The default setting **Automatically Delete Workload Pod when The Volume Is Detached Unexpectedly** (`true`, Longhorn 1.11.1 `references/settings.md`) makes Longhorn delete a controller-managed pod so the volume gets re-mounted. **That's what replaced the bitcoin pod.**

### 4. dmesg — the SIGKILL came from Talos

```bash
talosctl -n 192.168.1.152 dmesg | grep "2026-12-10T10:2[0-3]"
```
```
[10:22:57.854] [talos] OOM controller triggered {"controller": "runtime.OOMController"}
[10:22:57.863] [talos] Sending SIGKILL to cgroup {"cgroup": "/sys/fs/cgroup/kubepods/burstable/podb1927e29-a67d-4bf5-8f19-49b310bf9a16"}
[10:22:57.871] connection34:0: detected conn error (1020)
[10:22:57.871] connection33:0: detected conn error (1020)
[10:22:58.358] [talos] Sending SIGKILL to cgroup {"cgroup": "/sys/fs/cgroup/kubepods/besteffort/pod896dfb87-c341-4c05-8edc-42c4948321f4"}
[10:22:58.858] [talos] Sending SIGKILL to cgroup {"cgroup": "/sys/fs/cgroup/kubepods/burstable/pod48de2dd5-3ed1-4bfc-a6d1-8f5d2c034f49"}
[10:22:59.858] [talos] Sending SIGKILL to cgroup {"cgroup": "/sys/fs/cgroup/kubepods/besteffort/pod6e10494c-d23b-4a1c-acf9-d834a8429e80"}
```

UIDs to pods:

```bash
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,UID:.metadata.uid | grep -E "b1927e29|896dfb87|48de2dd5|6e10494c"
```
```
kube-system      cilium-7h2zk             48de2dd5-3ed1-4bfc-a6d1-8f5d2c034f49
longhorn-system  longhorn-manager-lcs64   896dfb87-c341-4c05-8edc-42c4948321f4
metallb-system   metallb-speaker-2556v    6e10494c-d23b-4a1c-acf9-d834a8429e80
```

`b1927e29` no longer exists: it was the old `instance-manager`, recreated since. The `connection3x: detected conn error` lines are the iSCSI sessions of the Longhorn volumes dropping with it.

This also answers an open item from [2026-11-10](./bitcoin-core-io-error-talos-oom-longhorn-pvc-recreated-empty.md#follow-ups): the BestEffort pod `896dfb87` / `e7821830` the OOM controller kept hitting **is `longhorn-manager`** (confirmed by UID this time).

The Talos SIGKILL shows up as `[talos] Sending SIGKILL to cgroup`, **not** as the kernel's `Out of memory: Killed process`.

### 5. I/O errors in dmesg — Longhorn iSCSI device, not the SSD (red herring)

```
[10:24:22.062] device offline error, dev sdg, sector 1363410944 op 0x1:(WRITE)
[10:24:22.042] EXT4-fs (sdg): This should not happen!! Data will be lost
[10:24:22.062] EXT4-fs (sdg): Remounting filesystem read-only
[10:24:23.466] sd 6:0:0:1: [sde] 2726297600 512-byte logical blocks: (1.40 TB/1.27 TiB)
[10:24:33.429] EXT4-fs (sdg): unmounting filesystem 6bd91a4d-00a6-4415-afab-08b7ab0f48c3.
[10:24:33.918] EXT4-fs (sde): mounted filesystem 6bd91a4d-00a6-4415-afab-08b7ab0f48c3 r/w with ordered data mode.
```

`sdg`/`sde` are the Longhorn engine's iSCSI device. 2726297600 × 512 B = 1395864371200 B, exactly the bitcoin volume. Filesystem `6bd91a4d...` left `sdg` and came back on `sde`. In-flight writes were lost; bitcoind came back at 853028 and verified the last 6 blocks without error — **no apparent corruption**.

### 6. Node memory — kubelet capacity bigger than real RAM

```bash
talosctl -n 192.168.1.152 dmesg | grep -c "OOM controller triggered"
talosctl -n 192.168.1.152 dmesg | grep -i -E "out of memory|oom-kill|killed process"
talosctl -n 192.168.1.152 read /proc/meminfo | head -3
kubectl describe node worker-prox
```
```
41

[2026-12-09T12:26:34] Memory cgroup out of memory: Killed process 9321 (bitcoind) total-vm:17557648kB, anon-rss:4902072kB
[2026-12-09T18:05:43] Memory cgroup out of memory: Killed process 141448 (bitcoind) total-vm:18018712kB, anon-rss:4882464kB

MemTotal:        9854844 kB
MemFree:          199668 kB
MemAvailable:    5073464 kB

Capacity:     memory: 11644796Ki
Allocatable:  memory: 11149180Ki
Allocated resources:  memory  4418Mi (40%)  11434Mi (105%)
```

41 OOM controller triggers since the last boot. Kubelet capacity (11.1 GiB) > real RAM (9.4 GiB) → **memory being taken away while the VM runs**.

The two kernel memcg OOMs of bitcoind on 12-09 are a separate thing: the container hit its own 5Gi limit. **Not investigated** (`dbcache` at the time not recorded).

### 7. Proxmox — balloon confirmed

```bash
root@server:~# qm config 108 | grep -E "^(memory|balloon)"
balloon: 10032
memory: 16032
```

Host: `RAM usage 81.03% (18.94 GiB of 23.37 GiB)`, KSM 1.31 GiB, swap 545 MiB. Above ~80%, Proxmox auto-ballooning reclaims memory from ballooned VMs down to each one's minimum.

## Fix

Applied in Proxmox (outside Git) on 2026-12-10:

- VM 108: balloon minimum removed, balloon disabled.
- Max memory 16032 MB → **12 GB**: 16 GB fixed doesn't fit in the host.
- VM rebooted, so the kubelet reads the right capacity at boot.

No manifest changed.

Why this way:

1. **No balloon on a Kubernetes node.** The kubelet reads memory capacity only at startup and doesn't notice the balloon shrinking the VM. The scheduler counts memory that's no longer there.
2. **12 GB, not 16.** The host has 23.37 GiB; everything else on it (other VMs, the host itself) used ~9.4 GiB. 16 GB fixed → ~25.4 GiB, more than the host has (swap, or a VM killed). 12 GB → ~21 GiB (89.7%).
3. **No memory limit on Longhorn.** With a limit, Talos would leave it alone, but the **kernel** would kill the instance-manager when it crossed the limit (its usage grows with rebuilds and volume count) — same result, all volumes on the node drop. The instance-manager is created by longhorn-manager, not a Deployment you can patch. And the next in line would be cilium and metallb-speaker anyway.
4. **Don't disable the Talos OOM controller.** Possible (`triggerExpression: "false"` in `OOMConfig`), but then only the kernel OOM killer is left, which acts only when RAM is fully gone — the node stalls in reclaim before that. The controller was the symptom: it fired 41 times because the node really was out of memory.

After the change Proxmox shows the VM at `98.67% (11.59 GiB of 11.75 GiB)`. **Expected without a balloon** — Proxmox no longer gets stats from inside the VM and shows all RAM the VM ever touched, including page cache (full during IBD). Not an alarm. Watch PSI and `MemAvailable` in Talos instead, and the **host** in Proxmox.

### Verification

```bash
# real RAM (MemTotal ~12 GB) and MemAvailable
talosctl -n 192.168.1.152 read /proc/meminfo | head -3

# memory pressure: "full avg10" well below 12
talosctl -n 192.168.1.152 read /proc/pressure/memory

# kubelet capacity updated
kubectl get node worker-prox -o jsonpath='{.status.capacity.memory}{"\n"}'

# dmesg resets on boot: should stay at 0 over the next days
talosctl -n 192.168.1.152 dmesg | grep -c "OOM controller triggered"

# Longhorn, Cilium and MetalLB restarts on worker-prox should not go up
kubectl -n longhorn-system get pods -o wide --field-selector spec.nodeName=worker-prox
kubectl get pods -A -o wide --field-selector spec.nodeName=worker-prox | grep -E "cilium|metallb"

# bitcoin volume healthy and bitcoind syncing
kubectl -n longhorn-system get volumes.longhorn.io pvc-864ed79b-987f-4ce2-afa8-911a12e480f5
kubectl -n bitcoin-core logs deploy/bitcoin-core --tail=5
```

## Follow-ups

- [ ] Confirm over the next days that `OOM controller triggered` stays at 0 and `longhorn-manager` restarts stop climbing (were at 172).
- [ ] Proxmox host at 89.7% RAM with swap in use. More RAM for worker-prox means taking it from another VM. Check whether the host uses ZFS and how much the ARC takes (`/proc/spl/kstat/zfs/arcstats`).
- [ ] Limits on the node summed to 105% (overcommit). Consider requests = limits on bitcoind so the scheduler counts its memory for real.
- [ ] bitcoind kernel OOMs on 12-09 (`anon-rss` ~4.9 GB at the 5Gi limit): check `dbcache` vs limit (`dbcache + maxmempool + ~500 MB` must stay under the limit).
- [ ] After IBD: lower `dbcache` and bitcoind memory, as planned in the [init runbook](./bitcoin-core-kubernetes-init-knots-vm-migration.md#follow-ups).
- [ ] The 30 `engine-image` restarts and the 2026-12-08 event (~47h before) weren't investigated. Probably the same cause.
- [ ] Update `CLAUDE.md` (Cluster facts): worker-prox = VM 108, 12 GB fixed, no balloon.
