# Grafana Alloy — Pi-hole VM

Grafana Alloy agent installed on the Pi-hole VM (`192.168.1.233`), shipping the SSH/auth log to Loki running in the Kubernetes cluster. Log shipping added on 2026-12-19; see the [runbook](../../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).

## Overview

| Item | Value |
|------|-------|
| Agent | Grafana Alloy (apt package, runs as user `alloy`) |
| Config | `/etc/alloy/config.alloy` |
| Loki endpoint | `http://192.168.1.192:3100` |

## Log sources

| Job | Path | Labels | Description |
|-----|------|--------|-------------|
| `authlog` | `/var/log/auth.log` | `host="pihole"`, `app="ssh"` | SSH / auth logs |

The labels match the Nextcloud VM's `authlog` job, so one query covers both VMs and `host` tells them apart:

```
{job="authlog", host=~"nextcloud|pihole"} |~ `(?i)invalid|failed|failure`
```

This is the query of the "ssh" panel in the Grafana `proxmox` dashboard.

The config also keeps the original metrics part (`prometheus.exporter.unix` + `prometheus.scrape`). Its `forward_to` is still empty, so **no metrics leave the VM**.

## Differences from the Nextcloud config

- **`__path__ = "/var/log/auth.log"`, no `*`.** A glob would also match `auth.log.1`, which is re-read after rotation, and `auth.log.N.gz`, which is gzip and would need a `decompression` block. Nextcloud uses `auth.log*`; this one is different on purpose.
- **The `alloy` user must be in the `adm` group.** On Ubuntu `auth.log` is `root:adm`, and the apt package runs Alloy as `alloy`. Without the group the file can't be read and the panel stays empty.

## Apply / install

Install Alloy as in the [Nextcloud Alloy README](../../nextcloud/alloy/README.md#install-on-a-fresh-vm), then:

```bash
sudo cp config.alloy /etc/alloy/config.alloy
sudo usermod -aG adm alloy          # auth.log is root:adm
sudo systemctl restart alloy
sudo systemctl status alloy
sudo journalctl -u alloy -n 50 --no-pager | grep -i 'error\|permission'
```

Check in Grafana, Explore, datasource `loki`: `{job="authlog", host="pihole"}` must return lines.
