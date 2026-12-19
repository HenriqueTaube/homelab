# Bitcoin Knots (retired)

> **Retired. Proxmox VM 103 (`knots`, `192.168.1.151`) was destroyed on 2026-12-19 (`qm destroy 103`).** This folder is kept as history only. Nothing on the network uses it any more:
>
> - Bitcoin node: `apps/bitcoin-core` in the `gitops` repo, in the cluster (Bitcoin Core, not Knots). See the [Bitcoin Core init runbook](../../runbooks/bitcoin-core-kubernetes-init-knots-vm-migration.md).
> - Electrum server: `apps/electrs` in the `gitops` repo. See the [electrs init runbook](../../runbooks/electrs-kubernetes-init-mempool-to-bitcoin-core-rpcauth.md).
> - mempool has used the in-cluster node since 2026-12-14.
> - Logs: bitcoind/electrs logs now come from the pods, collected by the Alloy DaemonSet (`{namespace="bitcoin-core", container="bitcoind"}`, `{namespace="electrs", container="electrs"}`). The `job="bitcoind"`, `job="electrs"`, `job="syslog_knots"` and `host="knots"` streams in Loki are old data and stop at the shutdown.
>
> The two passthrough disks listed below (Kingston SA400S37 960GB on `scsi1`, Crucial BX500 1TB on `scsi2`) are physical disks, so `qm destroy` does not erase them. **They are almost certainly the ~2 TB disk now passed through to VM 108 (`scsi3`) for bitcoin-core** (Longhorn disk `ssd-bitcoin`). Not yet confirmed on the host: don't wipe them. The VM's last Proxmox config is in [`config/proxmox-vm-103.conf`](./config/proxmox-vm-103.conf). See the [shutdown runbook](../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).

Bitcoin Knots full node with Electrs for personal wallet connection, ran on an Ubuntu VM in Proxmox until 2026-12-19.

## Stack

| Component | Details |
|-----------|---------|
| VM | Proxmox (Ubuntu) |
| Bitcoin node | Bitcoin Knots (`bitcoind`) |
| Wallet server | Electrs (Electrum Rust Server) |
| Index DB | RocksDB (used by electrs) |
| Electrum port | `0.0.0.0:50001` |

## Storage

Two passthrough disks from Proxmox (VM 103), joined into a single LVM volume group inside the VM:

| Proxmox device | Disk | Size | Inside VM |
|----------------|------|------|-----------|
| scsi1 | Kingston SA400S37 960GB | 960 GB | `/dev/sdb` |
| scsi2 | Crucial BX500 1TB | 1 TB | `/dev/sdc` |

Both disks combined into `vg_knots` → mounted at `/mnt/knots`.

### LVM layout

| Disk | Size | Role |
|------|------|------|
| `sdb` | 894GB | LVM physical volume |
| `sdc` | 931GB | LVM physical volume |
| `vg_knots` | 1.78TB | Volume group (both disks) |
| `lv_knots` | 1.78TB | Logical volume → `/mnt/knots` |

> No RAID — disks combined linearly for maximum space. If one disk dies, data is lost.

### Recreate LVM on a fresh install

```bash
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate vg_knots /dev/sdb /dev/sdc
sudo lvcreate -l 100%FREE -n lv_knots vg_knots
sudo mkfs.ext4 /dev/vg_knots/lv_knots
sudo mkdir -p /mnt/knots
sudo mount /dev/vg_knots/lv_knots /mnt/knots

# Add to /etc/fstab for auto-mount
echo '/dev/vg_knots/lv_knots /mnt/knots ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

## Data layout

```
/mnt/knots/
├── .bitcoin/     ← bitcoind data + debug.log
└── electrs/      ← electrs RocksDB index
```

## Config files

| File | Location on VM | Purpose |
|------|---------------|---------|
| `config/bitcoin.conf` | `/mnt/knots/.bitcoin/bitcoin.conf` | Bitcoin Knots config |
| `config/config.toml` | `~/.electrs/config.toml` (user `knots`, i.e. `/home/knots/.electrs/config.toml`) | Electrs config |

electrs runs as a systemd service (`electrs.service`, `User=knots`), `ExecStart` with no args — it picks up `config.toml` from the default per-user config dir, not `/etc/electrs`. Logs go to `/var/log/electrs.log`, not journald (`StandardOutput`/`StandardError=append:...` in the unit).

## Key settings

**bitcoind**
```
txindex=1        ← required by electrs
dbcache=2048     ← 2GB RAM cache for faster sync
maxconnections=40

rpcuser / rpcpassword   ← needed for mempool backend's direct Core RPC (runs off-VM,
                           can't use cookie auth — not network-shareable)
rpcallowip / rpcbind    ← restricted to the LAN subnet
zmqpubrawblock / zmqpubrawtx  ← mempool backend's block/tx notifications
```

**electrs**
```
daemon_rpc_addr = 127.0.0.1:8332   ← talks to bitcoind locally
electrum_rpc_addr = 0.0.0.0:50001  ← wallet connects here
auth = "mempool:<password>"        ← must match bitcoind's rpcuser/rpcpassword;
                                      key is "auth", NOT "cookie" (silently ignored)
```

> Since `bitcoind` has `rpcuser`/`rpcpassword` set, it never writes `.bitcoin/.cookie`.
> If `electrs`'s `config.toml` doesn't set `auth`, it defaults to cookie-file auth and
> fails at startup with `failed to open bitcoind cookie file: ... No such file or directory`.

## Observability

Logs were shipped to Loki via Grafana Alloy until the VM was destroyed (2026-12-19). See [`alloy/`](./alloy/README.md).
