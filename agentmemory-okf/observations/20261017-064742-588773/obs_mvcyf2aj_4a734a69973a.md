---
type: CommandRun
title: Run sanoid-syncoid-monitor.sh on pve.root
description: Deploys and executes ZFS pool/snapshot health monitor on Proxmox host
resource: agentmemory://observation/obs_mvcyf2aj_4a734a69973a
tags: ["ZFS pool health monitoring", "sanoid syncoid snapshot backup", "capacity threshold warning", "commandrun"]
timestamp: 2026-10-17T22:14:26.382952+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 6
confidence: 1
---
# Summary

Deployed and ran the sanoid/syncoid monitoring script on the Proxmox host. All pools are healthy/online, but beta is nearing capacity at 87%, and dpool docker/podman datasets lack any daily or monthly snapshots — a critical backup gap requiring attention.

## Facts
- Script copied to /usr/local/bin/sanoid-syncoid-monitor.sh on pve.root and made executable (chmod 755)
- All 6 zpools (home, rpool, alpha, tank, beta, dpool) report ONLINE health
- Capacity warning: beta pool at 87% (others 1-68%)
- CRITICAL: dpool/docker and many dpool/podman datasets have no daily or monthly snapshots
- Script exit code captured via SCRIPT_EXIT (output truncated before value shown)

## Concepts
- ZFS pool health monitoring
- sanoid syncoid snapshot backup
- capacity threshold warning

## Files
- `/usr/local/bin/sanoid-syncoid-monitor.sh`

_Importance: 6 · Confidence: 1_
