---
type: CommandRun
title: sanoid-syncoid-monitor.service failed with exit code 2
description: Proxmox ZFS monitoring reports many podman datasets missing snapshots
resource: agentmemory://observation/obs_mvds8noi_0896eb6d68e2
tags: ["ZFS snapshots", "Sanoid", "Syncoid", "systemd service", "Proxmox", "podman datasets", "commandrun"]
timestamp: 2026-10-18T12:09:15.995941+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

The monitoring service on the Proxmox host failed because its Sanoid/Syncoid monitoring script exited with code 2. Its logs show widespread missing daily and monthly snapshots across podman ZFS datasets, indicating a snapshot-policy or monitoring-threshold issue that needs investigation.

## Facts
- systemctl status on pve shows sanoid-syncoid-monitor.service failed with Result: exit-code since 2026-10-18 00:00:01 CDT, about 7 hours ago
- ExecStart /usr/local/bin/sanoid-syncoid-monitor.sh exited with status 2
- The service is triggered by sanoid-syncoid-monitor.timer
- Logs include CRITICAL messages that many tank/dpool/podman/* datasets have no daily snapshots at all and no monthly snapshots at all
- The captured status output was truncated after many CRITICAL lines

## Concepts
- ZFS snapshots
- Sanoid
- Syncoid
- systemd service
- Proxmox
- podman datasets

## Files
- `/etc/systemd/system/sanoid-syncoid-monitor.service`
- `/usr/local/bin/sanoid-syncoid-monitor.sh`

_Importance: 6 · Confidence: 1_
