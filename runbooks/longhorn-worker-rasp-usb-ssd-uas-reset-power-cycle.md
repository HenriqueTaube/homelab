# Longhorn — worker-rasp USB SSD hung again — UAS resets, `talosctl reboot` stuck, power-cycle needed

> Second time for the same disk. In [Longhorn disk replacement on worker-prox](./longhorn-disk-replacement-worker-prox-and-rasp-usb-ssd-reset.md) this USB SSD reset and came back as `sdh`, taking 5 volumes to `faulted`. That runbook left "find the cause of the USB reset (UAS / power)" as a follow-up. This time the kernel log points to **UAS**.

## What happened

The USB SSD on `worker-rasp` (Longhorn disk `ssd`) failed. The exact time and the kernel log of the moment were **not captured**: the Talos `dmesg` lives in memory and was lost on reboot.

`talosctl reboot` didn't reboot the node. It only came back after **unplugging and re-plugging the Pi's power**. Boot was around 15:08 UTC. The SSD came back as `/dev/sda`, volume `e-ssd` mounted on `/var/mnt/ssd`, and Longhorn started rebuilding the rasp replicas from the healthy copies on `worker-prox` (disk `hd-barracuda`).

At **15:20–15:21 UTC, mid-rebuild, the SSD hung again**: UAS command timeouts, then a USB reset. This time the reset worked — the device stayed `sda` and the mount survived — but the replicas being rebuilt were marked `in error` and Longhorn restarted the rebuild. No new UAS errors from 15:21 to at least 15:35.

**No volume went `faulted`** this time: every volume had a healthy copy on `worker-prox`. Nothing was deleted or changed in Longhorn, and nothing in Git.

**Root cause (likely):** the SATA-USB adapter running in **UAS** mode hangs under heavy write load, and USB link power management (U1) fails too. The Longhorn rebuild is exactly that kind of load. **Not confirmed:** insufficient USB power from the Pi.

**Status: node recovered, rebuilding.** All volumes reaching `healthy` is **not confirmed** yet. UAS still enabled (see [Follow-ups](#follow-ups)).

## Environment

| Item | Value |
|---|---|
| Node | `worker-rasp` — Raspberry Pi 5, `192.168.1.91`, Talos v1.13.2 |
| Disk | **KINGSTON SA400S37120G (120 GB)** on a SATA-USB adapter, USB 3 port (`usb 4-1`), driver **`uas`** |
| Talos volume | `e-ssd` on `/dev/sda1` → `/var/mnt/ssd` |
| Longhorn disk | `ssd`, path `/var/mnt/ssd/longhorn` |
| Rasp instance-manager IP | `10.244.2.12` |
| Healthy copies | `worker-prox`, disk `hd-barracuda` |

Volumes involved:

| PV | PVC | Observed |
|---|---|---|
| `pvc-003a200b-...` | mempool / `mempool-mysql-longhorn` | rebuilt, `healthy` (~15:13) |
| `pvc-e163a298-...` | not identified | `healthy` (~15:13), back to `degraded` (~15:22), rebuilding again |
| `pvc-1625423a-...` | grafana-longhorn-db / `pg-grafana-longhorn-1` | rebuild failed, restarted (~15:22) |
| `pvc-b74c3dde-...` | grafana-longhorn-db / `pg-grafana-longhorn-3` | rebuild failed, restarted (~15:22) |
| `pvc-6f2b3eca-...` | loki / `loki-rwx` | rebuild failed, restarted (~15:22) |

## Symptoms

- Longhorn rasp replicas failing; `talosctl reboot` doesn't complete.
- After the power-cycle, during the rebuild, kernel log full of:
  ```
  uas_eh_abort_handler ... inflight: CMD OUT
  CDB: Write(10) ...
  uas_eh_device_reset_handler start
  usb 4-1: reset SuperSpeed USB device number 2 using xhci-hcd
  usb 4-1: disable of device-initiated U1 failed.
  ```
- Longhorn events: `Detected replica ... (10.244.2.12:<port>) in error` and `FailedRebuilding ... rpc error: code = Unavailable desc = error reading from server: EOF`.

## Timeline

> UTC, 2026-12-03 (local = UTC-3).

| Time | Event |
|---|---|
| before ~15:08 | Rasp SSD fails; `talosctl reboot` doesn't reboot the node |
| ~15:08 | Pi power-cycled, Talos boots (uptime in `talosctl dashboard`) |
| ~15:09 | `longhorn-manager` (23 restarts total), `engine-image` and `longhorn-csi-plugin` restart on the rasp; new `instance-manager-90f7cc...` |
| ~15:13 | Rebuilds done: `pvc-003a200b` (mempool-mysql) and `pvc-e163a298` `healthy` |
| ~15:13 | Rebuild in progress: `pvc-1625423a`, `pvc-b74c3dde` (grafana-longhorn-db), `pvc-6f2b3eca` (loki-rwx) |
| 15:20:42–15:21:05 | Dozens of `uas_eh_abort_handler ... inflight: CMD OUT` (stuck `Write(10)`) and one `Read(10)` |
| 15:21:12 | Stuck `Synchronize Cache` → `uas_eh_device_reset_handler start` → `usb 4-1: reset SuperSpeed USB device` → `U1` disable/enable failed → `reset_handler success` |
| ~15:21 | Rasp replicas of `pvc-6f2b3eca`, `pvc-1625423a`, `pvc-b74c3dde`, `pvc-e163a298` marked `in error`; `pvc-e163a298` back to `degraded` |
| ~15:22 | `FailedRebuilding` (`EOF`); Longhorn creates new replicas and restarts the rebuild |
| 15:21–15:35 | No new UAS errors; only `eth0: renamed from tmpXXXX` every 5 min (pods starting, normal) |

## Diagnosis

### 1. Longhorn on the rasp — components restarted, rebuild running

```bash
kubectl -n longhorn-system get pods -o wide --field-selector spec.nodeName=worker-rasp
kubectl -n longhorn-system get events --sort-by=.lastTimestamp | tail -60
```

The rasp Longhorn pods all showed restarts "14m ago" (boot time), and the events showed `Rebuilding` / `Rebuilt` / `Healthy` for the volumes above.

### 2. Talos disk and volume — back to normal after the power-cycle

```bash
talosctl -n 192.168.1.91 get disks
talosctl -n 192.168.1.91 get volumestatus
```
```
192.168.1.91   runtime     Disk   sda       2         120 GB   false       usb    naa.3001237923792379   SA400S37120G
192.168.1.91   runtime     VolumeStatus   e-ssd   2   partition   ready   /dev/sda1   120 GB
```

SSD back as `sda` and `e-ssd` `ready` on `/dev/sda1`. Unlike last time, no device rename to `sdh`.

### 3. Kernel — UAS hang and USB reset at 15:20–15:21

```bash
talosctl -n 192.168.1.91 dmesg | grep -iE "usb|uas|sd[a-z]|xfs|i/o error|reset" | tail -40
```
```
kern: info: [2026-12-03T15:20:42.959573755Z]: sd 0:0:0:0: [sda] tag#27 uas_eh_abort_handler 0 uas-tag 8 inflight: CMD OUT
kern: info: [2026-12-03T15:20:42.959593533Z]: sd 0:0:0:0: [sda] tag#27 CDB: Write(10) 2a 00 09 98 40 97 00 00 08 00
...
kern: info: [2026-12-03T15:21:13.152561516Z]: sd 0:0:0:0: [sda] tag#22 CDB: Synchronize Cache(10) 35 00 00 00 00 00 00 00 00 00
kern: info: [2026-12-03T15:21:13.176559664Z]: scsi host0: uas_eh_device_reset_handler start
kern: info: [2026-12-03T15:21:13.297019979Z]: usb 4-1: reset SuperSpeed USB device number 2 using xhci-hcd
kern: warning: [2026-12-03T15:21:13.344879349Z]: usb 4-1: disable of device-initiated U1 failed.
kern: warning: [2026-12-03T15:21:13.375109979Z]: usb 4-1: enable of device-initiated U1 failed.
kern: info: [2026-12-03T15:21:13.375587386Z]: scsi host0: uas_eh_device_reset_handler success
```

The adapter stops answering writes, the kernel aborts the in-flight commands, then resets the USB device. `uas_eh_abort_handler` → `uas_eh_device_reset_handler` → `usb reset` is the known pattern of an adapter with unstable UAS. The `U1` failures point at USB link power management too.

### 4. Longhorn — rasp replicas drop at the same moment

```
Warning Faulted  engine/pvc-6f2b3eca-...-e-0  Detected replica pvc-6f2b3eca-...-r-c21223ce (10.244.2.12:10000) in error
Warning Faulted  engine/pvc-1625423a-...-e-0  Detected replica pvc-1625423a-...-r-89eeb559 (10.244.2.12:10060) in error
Warning Faulted  engine/pvc-b74c3dde-...-e-0  Detected replica pvc-b74c3dde-...-r-e5bace13 (10.244.2.12:10050) in error
Warning Faulted  engine/pvc-e163a298-...-e-0  Detected replica pvc-e163a298-...-r-538de6dd (10.244.2.12:10020) in error
Warning FailedRebuilding engine/pvc-6f2b3eca-...-e-0  Failed rebuilding replica with Address 10.244.2.12:10000: ... failed to sync files [...] rpc error: code = Unavailable desc = error reading from server: EOF
```

`10.244.2.12` is the rasp instance-manager. The engines (on `worker-prox`) kept serving from their healthy replica, so the volumes only went `degraded`, not `faulted`.

### 5. Why `talosctl reboot` didn't work — likely, no log

No log of the moment. Most likely the same as last time: with the SSD hung, Talos gets stuck unmounting `/var/mnt/ssd` during the graceful shutdown and never finishes. Whether `--mode force` was tried was **not recorded**.

## Fix

Applied:

1. `talosctl reboot` → node didn't reboot.
2. **Power-cycled the Pi** → SSD back as `sda`, `e-ssd` mounted, Longhorn rebuilding.
3. Nothing deleted or changed in Longhorn (disk `ssd` and replicas kept). No Git change.

Next time, before pulling the plug:

```bash
# grab the kernel log first — it's lost on reboot
talosctl -n 192.168.1.91 dmesg > rasp-dmesg-$(date +%F-%H%M).log
talosctl -n 192.168.1.91 reboot --mode force
```

While Longhorn rebuilds after a reset, watch the kernel live — the rebuild is the trigger:

```bash
talosctl -n 192.168.1.91 dmesg -f --tail | grep --line-buffered -iE "uas|reset|usb|sda|i/o error"
# node summary, processes and kernel log; h/l switches node
talosctl -n 192.168.1.91,192.168.1.152 dashboard
```

### Verification

```bash
kubectl -n longhorn-system get volumes.longhorn.io -o custom-columns=NAME:.metadata.name,STATE:.status.state,ROBUST:.status.robustness
kubectl -n longhorn-system get nodes.longhorn.io worker-rasp -o jsonpath='{range .status.diskStatus.*}{range .conditions[*]}{.type}: {.status} {.message}{"\n"}{end}{end}'
talosctl -n 192.168.1.91 dmesg | grep -iE "uas_eh|reset" | tail
```

Expected: all volumes `healthy`, disk `ssd` `Ready: True` and `Schedulable: True`, no new `uas_eh_abort_handler`.

## Root cause

Likely causes, most likely first:

1. **SATA-USB adapter in UAS mode hanging under heavy writes.** The Longhorn rebuild (GBs of snapshots written in parallel) triggered the 15:21 reset. A reboot followed by a rebuild produces exactly the load that triggers it, so it can loop: rebuild → reset → replica in error → new rebuild.
2. **USB link power management (LPM / U1)** failing on the same device (`disable/enable of device-initiated U1 failed`).
3. **Not confirmed — power from the Pi's USB port.** The Pi already got a 5 A supply and a powered-hub test during an earlier DNS issue (`gitops/docs/troubleshooting/raspberry-pi.md`).

Fix to apply — disable UAS (and LPM if needed) for this adapter:

```bash
talosctl -n 192.168.1.91 read /sys/bus/usb/devices/4-1/idVendor
talosctl -n 192.168.1.91 read /sys/bus/usb/devices/4-1/idProduct
talosctl -n 192.168.1.91 read /proc/cmdline
```

Then add `usb-storage.quirks=<vid>:<pid>:u` (and `usbcore.quirks=<vid>:<pid>:k` to disable LPM, if needed) to the kernel args via an Image Factory schematic (Raspberry Pi overlay + `extraKernelArgs`) and `talosctl upgrade`. After the upgrade, `dmesg` should show the disk on `usb-storage`, not `uas`.

## Follow-ups

- [ ] Confirm **all** volumes reach `healthy` (not confirmed at the time of writing).
- [ ] Disable UAS on the adapter (`usb-storage.quirks=<vid>:<pid>:u`, optionally `usbcore.quirks=<vid>:<pid>:k`) via Image Factory schematic + `talosctl upgrade`.
- [ ] Use that upgrade to align the rasp Talos (1.13.2) with `talosctl` (1.13.8).
- [ ] Optional: if resets come back during rebuilds, lower Longhorn `Concurrent Replica Rebuild Per Node Limit` from 5 to 1 (UI setting, outside Git).
- [ ] If disabling UAS doesn't fix it: replace the SATA-USB adapter or use a powered USB hub.
- [ ] Ship Talos kernel logs to Loki (`machine.logging` / kernel logging) so the `dmesg` isn't lost on reboot.
- [ ] Alerts for Longhorn disk `Ready=False` and `degraded`/`faulted` volumes (already listed in the [previous runbook](./longhorn-disk-replacement-worker-prox-and-rasp-usb-ssd-reset.md#follow-ups)).
- [ ] Don't let the rasp hold the only healthy copy of anything — still only 2 storage nodes.
