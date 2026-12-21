---
type: CommandRun
title: Remote ZFS snapshot and pool status check via chained SSH
description: SSH root@10.1.2.1 then syncoid.polymicro.net using key /root/.ssh/id_rsa.pve.root
resource: agentmemory://observation/obs_mw58giz4_9eed73ad70d9
tags: ["ZFS snapshots", "zpool status", "chained SSH", "syncoid replication", "ZFS usedbysnapshots", "commandrun"]
timestamp: 2026-11-06T17:13:03.754701+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

Ran a chained SSH diagnostic to inspect ZFS snapshots and pool health on a remote offsite host. The prune-snaps log shows zero failures, and pool data1 is online but at 94% capacity with 26% fragmentation. Multiple snapshot types exist across datasets, indicating active hourly and syncoid replication schedules.

## Facts
- Chained SSH command executed: root@10.1.2.1 -> syncoid.polymicro.net via BatchMode
- SSH identity key used: /root/.ssh/id_rsa.pve.root
- /tmp/prune-snaps.log contains 0 occurrences of "FAIL" (prune job not failing)
- ZFS pool data1 status: ONLINE, 1.77T total, 1.67T allocated, 95.5G free, 94% capacity, 26% fragmentation, dedup 1.00x
- Snapshots present on datasets: data1/data, data1/home, data1/repository, data1/sources
- Snapshot naming includes autosnap (hourly/daily/yearly), syncoid_pve, and syncoid_offsite_pve
- Snapshot dates range from 2022-08-14 to 2026-11-06
- usedbysnapshots: data1/sources uses 270M, data1/data uses 184K, others 0B
- Command exit code: 0, no errors

## Concepts
- ZFS snapshots
- zpool status
- chained SSH
- syncoid replication
- ZFS usedbysnapshots

## Files
- `/tmp/prune-snaps.log`
- `/root/.ssh/id_rsa.pve.root`

_Importance: 5 · Confidence: 1_
