---
type: discovery
title: Offsite data1 dataset at 0 available space; tank pool healthy at 52%
description: ZFS pool and offsite sync status check
resource: agentmemory://observation/obs_mtoio4ro_e5f7c20d536c
tags: ["ZFS pool health", "offsite replication", "syncoid", "storage capacity", "snapshot retention", "discovery"]
timestamp: 2026-09-05T15:07:25.085046+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 6
confidence: 1
---
# Summary

Checked ZFS health on pve and offsite syncoid host. Local tank pool is healthy with ample free space. Offsite data1/sources retains recent autosnap snapshots through 2026-05-31. However, the offsite data1 dataset reports 0 bytes available with no quota set, indicating its backing pool is full — a capacity issue that could block future syncs.

## Facts
- tank pool: 20T size, 10.5T allocated, 9.55T free, 2% frag, 52% capacity, ONLINE/healthy
- all pools healthy (zpool status -x)
- offsite data1/sources last snapshots: autosnap_2025-10-16 daily, autosnap_2025-11-17 daily, autosnap_2026-05-31 yearly, autosnap_2026-05-31 daily
- offsite data1 dataset itself shows no snapshots (empty listing)
- offsite data1: 1.71T used, 0B available, 104K refer, quota none
- data1 AVAIL 0B with no quota implies parent pool is full

## Concepts
- ZFS pool health
- offsite replication
- syncoid
- storage capacity
- snapshot retention

_Importance: 6 · Confidence: 1_
