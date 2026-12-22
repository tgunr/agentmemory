---
type: CommandRun
title: ZFS pool and dataset inventory via SSH
description: Ran zpool list and zfs list on root@10.1.2.1
resource: agentmemory://observation/obs_mw52tnus_c25302e76c58
tags: ["ZFS", "zpool list", "zfs list", "storage monitoring", "SSH remote execution", "capacity planning", "commandrun"]
timestamp: 2026-11-06T14:35:18.913088+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

Executed an SSH command to inventory ZFS storage on remote host 10.1.2.1, listing pool capacities and per-dataset space usage. The alpha pool is critically full at 97% capacity and beta at 87%, indicating potential storage pressure requiring attention. Output was limited to the first 60 lines.

## Facts
- SSH to root@10.1.2.1 with BatchMode=yes and ConnectTimeout=8
- 7 pools online: alpha, beta, dpool, home, rpool, tank, tmpool
- alpha pool 97% full (7.07T allocated of 7.27T), beta 87% (4.78T of 5.45T)
- tank pool 63% full (12.7T used of 20T)
- All pools HEALTH ONLINE with 1.00x dedup
- Datasets include tank/vm/* VM disks and dpool/podman/* container datasets
- Output truncated by head -60

## Concepts
- ZFS
- zpool list
- zfs list
- storage monitoring
- SSH remote execution
- capacity planning

_Importance: 5 · Confidence: 1_
