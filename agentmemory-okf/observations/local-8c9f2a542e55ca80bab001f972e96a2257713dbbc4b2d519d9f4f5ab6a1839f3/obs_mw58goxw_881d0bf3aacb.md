---
type: CommandRun
title: List recent ZFS syncoid snapshots on remote host via SSH
description: Ran remote zfs list command on root@10.1.2.1 for alpha datasets
resource: agentmemory://observation/obs_mw58goxw_881d0bf3aacb
tags: ["ZFS snapshots", "syncoid", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-06T17:13:11.489803+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

An SSH command was executed on root@10.1.2.1 to list recent ZFS snapshots matching syncoid backup patterns for three alpha datasets. The output shows successful replication snapshots from November 5-6, 2026, with both local and offsite syncoid jobs present. This was a routine operational check of backup snapshot health.

## Facts
- SSH connected to root@10.1.2.1 with BatchMode=yes
- Three datasets checked: alpha/sources, alpha/data, alpha/repository
- Filtered snapshots matching syncoid_(offsite_)?pve_2026-11-0[456]
- alpha/sources snapshots: 2026-11-06 13:41:23 GMT and 13:41:32 GMT offsite
- alpha/data snapshots: 2026-11-05 04:00:48 GMT-06:00 offsite and 2026-11-06 13:37:14 GMT
- alpha/repository snapshots: 2026-11-06 13:39:45 GMT and 13:40:53 GMT offsite
- Command exited with code 0, no error

## Concepts
- ZFS snapshots
- syncoid
- SSH remote command execution

## Files
- `alpha/sources`
- `alpha/data`
- `alpha/repository`

_Importance: 3 · Confidence: 1_
