---
type: CommandRun
title: ZFS disk usage growth measured over 30 seconds on Proxmox
description: Measured tank/alpha/media/movies used space before and after sleep via SSH
resource: agentmemory://observation/obs_mvzixb2e_f2111818874f
tags: ["ZFS monitoring", "ZFS used property", "Proxmox VE storage", "commandrun"]
timestamp: 2026-11-02T17:19:25.761123+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 4
confidence: 1
---
# Summary

A terminal command queried the ZFS used property for tank/alpha/media/movies via SSH on pve.root, slept 30 seconds, queried again, and queried alpha/media/movies once. Usage increased by about 5GB in 30 seconds, indicating active writes to the dataset. The alpha/media/movies dataset shows notably lower usage (~559GB vs ~624GB), suggesting it may be a different snapshot, clone, or pool path.

## Facts
- First zfs used measurement for tank/alpha/media/movies: 624610508800 bytes (~624GB)
- Second measurement after 30-second sleep: 629697757184 bytes (~629GB), ~5GB growth
- alpha/media/movies measurement: 558958637056 bytes (~559GB)
- Command executed via SSH on host pve.root with exit code 0
- Implied growth rate roughly 170 MB/s between the two tank/alpha/media/movies readings

## Concepts
- ZFS monitoring
- ZFS used property
- Proxmox VE storage

_Importance: 4 · Confidence: 1_
