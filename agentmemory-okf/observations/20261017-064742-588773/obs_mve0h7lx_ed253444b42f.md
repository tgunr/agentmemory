---
type: CommandRun
title: ZFS pool data1 snapshot and capacity check on syncoid.polymicro.net
description: Remote script check_data1.sh reported dataset usage, snapshots, and pool free space
resource: agentmemory://observation/obs_mve0h7lx_ed253444b42f
tags: ["ZFS", "snapshot management", "pool capacity monitoring", "syncoid replication", "commandrun"]
timestamp: 2026-10-18T15:59:52.000650+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

A remote diagnostic script enumerated ZFS snapshots and capacity for pool data1 on syncoid.polymicro.net. The pool is at 74% capacity with 452G free; data1/data holds 792G and data1/repository sits around 19.1G with extensive historical snapshot retention. No errors were reported.

## Facts
- Pool data1: 1.32T allocated, 452G free, 74% capacity
- Dataset data1/data: 792G used, 396G available, 792G refer
- Dataset data1/repository: current refer ~19.1G, latest snapshot autosnap_2026-10-18_13:00:13_hourly
- data1/data has monthly, daily, and syncoid_pve snapshots from Oct 18 2026
- data1/repository retains snapshots spanning 2020-2026 (yearly/monthly/daily/hourly plus syncoid_truenas and syncoid_pve)
- Script transferred via scp chain from local to pve.root to syncoid.polymicro.net and executed over SSH

## Concepts
- ZFS
- snapshot management
- pool capacity monitoring
- syncoid replication

## Files
- `/tmp/check_data1.sh`

_Importance: 5 · Confidence: 1_
