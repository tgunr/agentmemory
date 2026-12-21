---
type: discovery
title: Retrieved sanoid-syncoid-monitor.sh from pve.root
description: SSH command cat'd /etc/usr/local/bin/sanoid-syncoid-monitor.sh on remote host
resource: agentmemory://observation/obs_mvds4aao_c82889a8d58d
tags: ["ZFS snapshot monitoring", "sanoid syncoid replication", "systemd service health checks", "bash alerting script", "discovery"]
timestamp: 2026-10-18T12:05:52.029621+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.root displayed the contents of the sanoid-syncoid-monitor.sh monitoring script. The script checks ZFS snapshot health per sanoid config templates, verifies systemd service status, attempts restarts on failure, and sends email alerts. This reveals the monitoring infrastructure for ZFS replication on the Proxmox host.

## Facts
- Script path: /etc/usr/local/bin/sanoid-syncoid-monitor.sh on host pve.root
- Script monitors sanoid snapshots and syncoid replications, sends alerts, restarts failed systemd services
- Config files referenced: /etc/sanoid/sanoid.conf, /etc/syncoid/syncoid.conf; log dir /var/log/syncoid
- Key functions: log, send_alert, restart_service, check_service_status, parse_sanoid_config, check_snapshots
- Uses set -euo pipefail, systemctl, zfs list, mail commands
- Supports templates: frequent, production, daily, backup with snapshot retention checks
- Output was truncated mid-script during zfs snapshot check logic

## Concepts
- ZFS snapshot monitoring
- sanoid syncoid replication
- systemd service health checks
- bash alerting script

## Files
- `/etc/usr/local/bin/sanoid-syncoid-monitor.sh`

_Importance: 3 · Confidence: 1_
