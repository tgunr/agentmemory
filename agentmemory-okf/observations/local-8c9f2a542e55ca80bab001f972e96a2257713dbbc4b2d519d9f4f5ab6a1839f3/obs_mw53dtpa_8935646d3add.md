---
type: CommandRun
title: ZFS pool status query via nested SSH
description: queried data1 pool on syncoid.polymicro.net through 10.1.2.1
resource: agentmemory://observation/obs_mw53dtpa_8935646d3add
tags: ["ZFS", "ZFS pool", "ZFS snapshots", "SSH", "syncoid", "commandrun"]
timestamp: 2026-11-06T14:50:59.608999+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 4
confidence: 1
---
# Summary

A nested SSH command was executed to inspect ZFS pool data1 on syncoid.polymicro.net. The pool is healthy but at 94% capacity, and snapshots are present on sources, data, and repository datasets. No quotas are configured on any dataset.

## Facts
- SSH chain: root@10.1.2.1 then root@syncoid.polymicro.net using BatchMode and identity key
- ZFS pool data1 health: ONLINE, capacity 94%, size 1.77T, allocated 1.67T
- Datasets listed: data1, data1/data, data1/home, data1/home/davec, data1/repository, data1/sources
- Snapshot counts: data1/sources 6, data1/data 6, data1/repository 4
- All dataset quotas are set to none; command exited with code 0

## Concepts
- ZFS
- ZFS pool
- ZFS snapshots
- SSH
- syncoid

_Importance: 4 · Confidence: 1_
