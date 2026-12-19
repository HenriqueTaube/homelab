# Grafana Alloy — Knots VM (retired)

> **Retired 2026-12-19:** VM 103 was destroyed, so nothing ships these streams any more. Old data stays in Loki until retention removes it. The Grafana `proxmox` dashboard no longer queries them: bitcoind/electrs come from the cluster pods, the "disk problem knots" panel (`syslog_knots`) was removed, and the "ssh" panel filters `host=~"nextcloud|pihole"`. See the [shutdown runbook](../../../runbooks/knots-vm-103-destroyed-alloy-logs-dashboard-pihole-ssh.md).

Grafana Alloy agent that shipped logs to Loki in the Kubernetes cluster.

## Overview

| Item | Value |
|------|-------|
| Config | `/etc/alloy/config.alloy` |
| Loki endpoint | `http://192.168.1.192:3100` |

## Log sources

| Job | Path | Description |
|-----|------|-------------|
| `bitcoind` | `/mnt/knots/.bitcoin/debug.log` | Bitcoin Knots node logs |
| `electrs` | `/var/log/electrs.log` | Electrs logs |
| `syslog_knots` | `/var/log/syslog` | System logs |
| `authlog` | `/var/log/auth.log` | SSH / auth logs |
