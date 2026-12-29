# Knots VM 103 destroyed — bitcoind/electrs logs from the cluster in Grafana, `proxmox` dashboard cleaned up, Pi-hole SSH logs to Loki

> Closes the Knots VM chapter: [Bitcoin Core — init](./bitcoin-core-kubernetes-init-knots-vm-migration.md) moved the node into the cluster, [electrs — init](./electrs-kubernetes-init-mempool-to-bitcoin-core-rpcauth.md) moved electrs and repointed mempool, and [Mempool — first day in-cluster](./mempool-in-cluster-txindex-db-password-rotation-multi-attach.md) left "shut down / remove the Knots VM" as a follow-up. The cluster Alloy used here was installed in [Prometheus + Alloy — init](./prometheus-alloy-kubernetes-init.md).

## What happened

After bitcoin-core, electrs and mempool were running in the cluster, the Grafana `proxmox` dashboard (uid `adfrk6h`) still read bitcoind/electrs logs from the old Knots VM. On 2026-12-19:

1. **bitcoind/electrs panels moved to the cluster pods.** No change to the cluster Alloy was needed: its `loki.source.kubernetes` already tailed every pod's stdout (the same stream as `kubectl logs` / k9s) since the original install, with `namespace` and `container` labels.
2. **Knots VM retired.** Proxmox VM 103 (`knots`, `192.168.1.151`) was destroyed from the Proxmox shell with `qm destroy 103`. Everything that came only from it was taken out of the dashboard.
3. **Pi-hole SSH logs added.** The Pi-hole VM (`192.168.1.233`) shipped nothing to Loki: its Alloy config was the package sample, with metrics going nowhere. It now ships `/var/log/auth.log`, and the "ssh" panel shows Nextcloud and Pi-hole together.

**Status: DONE.** The Pi-hole Alloy config is applied and working, and the new dashboard is imported and working (both confirmed by the user). VM 103 is destroyed. **Open:** confirm on the host that VM 103's two SSDs are bitcoin-core's disk, the vzdump job, and the optional cluster Alloy changes (see [Follow-ups](#follow-ups)).

No incident or error during the work. No command output was captured in the session, so this runbook has none.

Running on Proxmox after this: VM 102 `nextcloud` (`.224`), VM 104 `pihole` (`.233`), VM 107 `controlplane`, VM 108 `worker` (`worker-prox`). `worker-rasp` is the Raspberry Pi 5, not a VM.

## Environment

| Item | Value |
|---|---|
| Loki | `platform/loki`, 3.7.0, in-cluster `http://loki.loki.svc.cluster.local:3100`, LAN `http://192.168.1.192:3100` (MetalLB) |
| Grafana | 12.4.1, dashboard `proxmox` (uid `adfrk6h`), imported by hand (Dashboards > Import). Provisioned from gitops since 2026-12-28 |
| Cluster Alloy | DaemonSet in ns `alloy`, chart `grafana/alloy` (1.17.0), Alloy v1.23.0. **Manual Helm install, not in gitops** |
| Prometheus | `kube-prometheus-stack`, also a manual Helm install |
| Nextcloud VM | Proxmox VM 102, `192.168.1.224`, Alloy (apt): nextcloud, apache, borg, syslog, auth.log |
| Pi-hole VM | Proxmox VM 104, `192.168.1.233`, Alloy (apt): now `auth.log` |
| Knots VM | Proxmox VM 103, `192.168.1.151`, Bitcoin Knots + electrs. **Destroyed 2026-12-19** |

Where each log is now:

```
Cluster (Talos)                                     Proxmox VMs
 bitcoind / electrs pods (stdout)                    nextcloud .224: Alloy apt -> nextcloud, borg, syslog, authlog
   |  loki.source.kubernetes (API, like kubectl logs) pihole    .233: Alloy apt -> authlog (new)
 Alloy DaemonSet (ns alloy, Helm)                    knots     .151: VM 103 DESTROYED 2026-12-19
   |                                                   |
   +--------------> Loki 3.7.0 (LB 192.168.1.192:3100) <+
                              |
                    Grafana 12.4.1, dashboard "proxmox"
```

| Origin | Labels | Example |
|---|---|---|
| Cluster pods | `namespace`, `pod`, `container`, `node`, `app` | `{namespace="bitcoin-core", container="bitcoind"}` |
| VMs (files) | `job`, `host`, `app` | `{job="authlog", host="pihole"}` |
| Kubernetes events | `job="kubernetes-events"` | |
| Knots VM (old data only) | `job` = `bitcoind` / `electrs` / `syslog_knots` / `authlog`, `host="knots"` | stops at the shutdown, kept until Loki retention |

UIDs, IPs and image tags are never labels (cardinality).

## Changes

### 1. bitcoind / electrs panels: from the VM to the pods

| Panel | Before (Knots VM) | After (cluster) |
|---|---|---|
| bitcoind | `{job="bitcoind"}` | `{namespace="bitcoin-core", container="bitcoind"}` |
| electrs | `{job="electrs"}` | `{namespace="electrs", container="electrs"}` |

Filtered by `namespace` + `container`, not `app`: the cluster Alloy fills `app` only from `app.kubernetes.io/name`, and the gitops apps use the plain `app:` label. bitcoind logs to stdout only (`printtoconsole=1`, `nodebuglogfile=1`), so the pod stream has everything.

### 2. Knots VM removed from the dashboard

| Panel | Change | Why |
|---|---|---|
| disk problem knots (`{job="syslog_knots"}`) | **Removed** | `syslog_knots` came only from VM 103 |
| ssh (`{job="authlog"}`) | Kept, filtered by `host` | `job="authlog"` came from the Knots VM **and** Nextcloud. Without a `host` filter, the old Knots lines would keep showing up while they are inside the time range |

The grid was rearranged so the removed panel leaves no hole.

### 3. Pi-hole `auth.log` to Loki

Added to the existing `/etc/alloy/config.alloy` on the Pi-hole VM (the metrics part was left as it was). Repo copy: [`infrastructure/pihole/alloy/config.alloy`](../infrastructure/pihole/alloy/config.alloy).

```alloy
// Only the live file, no "*": a glob would also match auth.log.1 (re-read after
// rotation) and auth.log.N.gz (binary, needs a decompression block).
// The alloy user needs read access: sudo usermod -aG adm alloy
local.file_match "pihole_logs" {
  path_targets = [
    {
      __path__ = "/var/log/auth.log",
      job      = "authlog",
      host     = "pihole",
      app      = "ssh",
    },
  ]
}

loki.source.file "pihole_logs" {
  targets    = local.file_match.pihole_logs.targets
  forward_to = [loki.write.loki.receiver]
}

loki.write "loki" {
  endpoint {
    url = "http://192.168.1.192:3100/loki/api/v1/push"
  }
}
```

Applied on the VM:

```bash
sudo cp config.alloy /etc/alloy/config.alloy
sudo usermod -aG adm alloy          # auth.log is root:adm on Ubuntu; Alloy from apt runs as user "alloy"
sudo systemctl restart alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i 'error\|permission'
```

| Decision | Why |
|---|---|
| `__path__ = "/var/log/auth.log"`, no `*` | A glob also picks up `auth.log.1` (read again after rotation) and `auth.log.N.gz` (gzip, needs a `decompression` block). Nextcloud uses `auth.log*`; the Pi-hole is different on purpose |
| `usermod -aG adm alloy` | Without it Alloy can't read `auth.log` and the panel stays empty |
| Same labels as Nextcloud (`job="authlog"`, `app="ssh"`), `host="pihole"` | One query for both VMs, split by `host` |

"ssh" panel query after this:

```
{job="authlog", host=~"nextcloud|pihole"} |~ `(?i)invalid|failed|failure`
```

### 4. VM 103 destroyed

From the Proxmox host shell:

```bash
qm destroy 103
```

Proxmox deletes the VM config and the disks it owns on Proxmox storage (the 64G OS disk and the EFI disk on `local-lvm`). **Physical passthrough disks (`/dev/disk/by-id/...`) are not owned by the VM, so `qm destroy` does not erase them.** VM 103 had two:

| Slot | Disk (by-id) | Use |
|---|---|---|
| `scsi1` | `ata-KINGSTON_SA400S37960G_50026B7687897116` | LVM `vg_knots` (Knots chain) |
| `scsi2` | `ata-CT1000BX500SSD1_2411E89FFAF6` | LVM `vg_knots` |

The last VM 103 config is kept as history in [`infrastructure/knots-bitcoin/config/proxmox-vm-103.conf`](../infrastructure/knots-bitcoin/config/proxmox-vm-103.conf).

**These two SSDs are almost certainly bitcoin-core's disk now. Don't wipe them.** The gitops `infrastructure/longhorn` README describes the `ssd-bitcoin` Longhorn disk on `worker-prox` as "two SSDs (Crucial BX500 1TB + Kingston A400 960GB) joined into one volume on the Proxmox host, VM slot `scsi3`", and the ~1954 GB seen by Talos matches 894 GB + 931 GB. Not yet confirmed on the host (see [Verification](#verification)). The other Kingston 960GB (`...6926`) belongs to the Nextcloud VM 102.

Without `--purge`, `qm destroy` also leaves VM 103 in any backup job that lists it by ID. The repo copy of `/etc/pve/jobs.cfg` lists it: `vmid 102,103,104,107,108`. That copy also says **`enabled 0`** (job disabled) and storage `pendriveteste` with `prune-backups keep-all=1`, which contradicts the Proxmox README (weekly, keep 2). The repo copy may just be old; check the live file.

## Final state of the `proxmox` dashboard (9 panels)

| Panel | Query | Source |
|---|---|---|
| Backup Longhorn | `{namespace="longhorn-system"} \|~ "Completed"` | cluster |
| ssh | `{job="authlog", host=~"nextcloud\|pihole"} \|~ "(?i)invalid\|failed\|failure"` | `.224` + `.233` |
| ultimo backup ok | `{job="borg"} \|= "ultimo backup"` | `.224` |
| bitcoind | `{namespace="bitcoin-core", container="bitcoind"}` | cluster |
| nextcloud warning | `{host="nextcloud"} \|= "warning"` | `.224` |
| electrs | `{namespace="electrs", container="electrs"}` | cluster |
| nextcloud errors | `{host="nextcloud"} \|~ "(?i)(error\|fatal\|exception\|fail)"` | `.224`. Fixed 2026-12-28, see below |
| disk problem nextcloud | `{job="syslog", host="nextcloud"} \|= "error" \|~ "(?i)(disk\|filesystem\|I/O)"` | `.224`. Host filter added 2026-12-28 |
| error borg | `{job="borg"} \|= "borg error"` | `.224` |

JSON: [`kubernetes/grafana/config/proxmox.json`](../kubernetes/grafana/config/proxmox.json). It replaces the old `proxmox-1782525535186.json` (version 11, no Backup Longhorn panel, Knots queries). Since 2026-12-28 the dashboard is provisioned from gitops (`platform/grafana/overlays/homelab/dashboards/proxmox.json`), so it's no longer imported by hand. See [the automated updates project runbook](./project-automated-updates-n8n-flux.md#how-to-change-a-grafana-dashboard).

**Fixed on 2026-12-28 in the repo JSON (version 15, homelab `ce26b19`), live through gitops provisioning (`5bf8e10`):**
- "nextcloud errors" used `|=`, which matches the literal text `error|Error|ERROR|...` with the pipes, so it never matched anything. It is now `` |~ `(?i)(error|fatal|exception|fail)` ``. Its target also pointed to an old datasource (`efgwq9itpyio0d`); it now uses `dfkadlswcwf0gf`.
- "disk problem nextcloud" read `{job="syslog"}` from every host; it now filters `host="nextcloud"`.

## Optional cluster Alloy changes (not applied)

The kubernetes agent drafted a new `alloy-values.yaml` with two changes. **Neither is needed** for the dashboards above, and whether either was applied with `helm upgrade` is **not confirmed**:

1. **`app` label from the `app:` pod label** (draft from 2026-12-15). Only makes `{app="electrs"}` possible; `namespace` + `container` already work.
2. **Each Alloy pod tails only its own node's pods.** Today the 3 DaemonSet pods all tail every container, and every line goes 3x through the API server/kubelet. Loki probably drops the duplicates (same line, same timestamp), so this is an optimization, not a fix. Pattern from the Alloy docs ("Limit to only Pods on the same node"):

   ```alloy
   discovery.kubernetes "pods" {
     role = "pod"

     selectors {
       role  = "pod"
       field = "spec.nodeName=" + coalesce(sys.env("HOSTNAME"), constants.hostname)
     }
   }
   ```

   This only works if the DaemonSet sets `HOSTNAME` from `spec.nodeName` (chart 1.17.0 does). **Without it, Alloy finds no pods and stops collecting.** Check before upgrading:

   ```bash
   kubectl -n alloy get ds alloy -o yaml | grep -A3 'name: HOSTNAME'
   helm upgrade alloy grafana/alloy -n alloy -f alloy-values.yaml
   kubectl -n alloy port-forward ds/alloy 12345:12345     # UI: all components green
   ```

Related, also not changed: with no Alloy clustering, `loki.source.kubernetes_events` runs on every replica, so each Kubernetes event is collected 3 times.

## Verification

Pi-hole VM:

```bash
sudo systemctl status alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i 'error\|permission'    # nothing
```

Proxmox host:

```bash
qm list                                                       # no 103
qm config 108 | grep -E '^scsi'                               # scsi3 = the bitcoin disk: what device?
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,SERIAL,MOUNTPOINT        # vg_knots on the BX500 + Kingston ...7116?
pvs; lvs                                                      # LVM on the host
cat /etc/pve/jobs.cfg                                         # backup job: 103 must not be listed; enabled?
pvesh set /cluster/backup/backup-e7f200cd-9c71 --vmid 102,104,107,108   # if 103 is still there
```

Grafana, Explore, datasource `loki`:

```
{namespace="bitcoin-core", container="bitcoind"}
{namespace="electrs", container="electrs"}
{job="authlog", host="pihole"}
{job="authlog", host="nextcloud"}
```

All four must return lines.

## Timeline (2026-12-19, -03:00, from the session timestamps)

| Time | Event |
|---|---|
| 12:37 | Start: goal is bitcoind/electrs logs in Grafana, same as k9s. Alloy, Loki, Grafana, Prometheus and kube-prometheus-stack docs downloaded for the k8s agent |
| ~12:40 | Confirmed the cluster Alloy already collects pod stdout. bitcoind/electrs panels switched to the pod queries. Optional `alloy-values.yaml` drafted |
| 12:46 | Decided: the Alloy `helm upgrade` is optional, not needed for the dashboard |
| 12:55 | Decision to turn off the Knots VM: "disk problem knots" removed, "ssh" filtered by host |
| 12:59 | Pi-hole Alloy config written (`auth.log`), "ssh" panel now `host=~"nextcloud\|pihole"` |
| ~13:02 | User applied the Pi-hole config and imported the dashboard: both working. VM 103 destroyed with `qm destroy 103` |

## Lessons

1. **The cluster Alloy was already collecting everything.** `loki.source.kubernetes` tails every pod, so a new app needs a query, not an Alloy change. Check the labels in Explore before editing the Helm values.
2. **Query cluster apps by `namespace` + `container`.** `app` is empty for the gitops apps because they use `app:`, not `app.kubernetes.io/name`.
3. **When retiring a host, look for shared `job` names.** `authlog` came from two VMs; deleting the panel would have lost Nextcloud, and leaving it alone would have shown stale Knots lines. Filter by `host` instead.
4. **`|=` is a literal match.** `|= "a|b"` looks for the text `a|b`. Use `|~` for alternatives.
5. **Don't glob rotated logs** in `loki.source.file` unless you want them: `auth.log*` also reads `auth.log.1` again and the `.gz` files.
6. **`qm destroy` leaves physical passthrough disks and ID-listed backup jobs alone.** Check both afterwards.

## Follow-ups

- [ ] **VM 103's disks** (Kingston `...7116`, Crucial BX500 `2411E89FFAF6`): confirm on the host that they are VM 108's `scsi3` (bitcoin-core), as the gitops Longhorn README says. Record the device here and in [`infrastructure/proxmox`](../infrastructure/proxmox/README.md).
- [ ] **vzdump job:** check `/etc/pve/jobs.cfg`: remove `103` from `vmid`, and check whether the job is `enabled` at all (the repo copy says `enabled 0`). Old VM 103 backups on the pendrive are not removed by `qm destroy`; delete them when no longer wanted.
- [ ] Re-copy the live Proxmox configs into `infrastructure/proxmox/config/` (`/etc/pve/jobs.cfg`, `/etc/pve/qemu-server/*.conf`, `/etc/fstab`): the repo copies are older than the 09-25, 09-30 and 12-10 fixes (fstab without `nofail`, 108 still with the failing ST500LM012, balloon and no `scsi3`).
- [x] **"nextcloud errors" panel** (regex + datasource) and **"disk problem nextcloud"** (host filter): fixed in `kubernetes/grafana/config/proxmox.json` on 2026-12-28.
- [ ] Check that "nextcloud errors" now shows lines (the fix went live through gitops provisioning, `5bf8e10`; no re-import needed).
- [x] **gitops `apps/mempool`:** `service-knots.yaml` / `endpoints-knots.yaml` (pointing to `192.168.1.151`). **Already done** on 2026-12-16 in gitops `51b3827` ("move secret mempool-db for overlays and remove knots files").
- [ ] **gitops `docs/troubleshooting/loki.md`:** still says "External VMs (like the Bitcoin node)". The external Alloy VMs are now Nextcloud (`.224`) and Pi-hole (`.233`).
- [ ] **Cluster Alloy:** decide on the optional `alloy-values.yaml` (`app` label + per-node filter), and on the 3x `kubernetes_events`. If applied, update [`kubernetes/alloy`](../kubernetes/alloy/README.md) and `install/alloy-values.yaml`.
- [ ] Pi-hole Alloy metrics (`prometheus.scrape` with empty `forward_to`): either send them to Prometheus or drop that block.
- [ ] Alloy and kube-prometheus-stack are still manual Helm installs, not in gitops.
