---
type: CommandRun
title: ZFS dataset usage and syncoid replication status on pve
description: SSH query of tank/beta/3cl datasets and syncoid log tail
resource: agentmemory://observation/obs_mvzihi5i_e6558d33c6bb
tags: ["ZFS", "syncoid", "ZFS replication", "存储监控", "commandrun"]
timestamp: 2026-11-02T17:07:08.443374+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 3
confidence: 1
---
# Summary

An SSH command was executed on pve.root to list ZFS dataset usage under tank/beta/3cl and display the tail of the syncoid replication log. The output reveals five datasets with significant usage and recent syncoid activity, including incremental sends for most datasets and full initial sends for tank/beta/3cl/3d and tank/beta/3cl/cnc.

## Facts
- Host: pve, timestamp Mon Nov 2 11:07:08 AM CST 2026
- ZFS datasets under tank/beta/3cl: 3cl (838G used / 13.6G refer), 3d (15.8G used / 15.7G refer), cnc (15.2G used / 10.8G refer), design (793G used / 722G refer), laser (221M used / 221M refer)
- Syncoid log shows incremental replications for design, laser, 3cl, 3d, and cnc between late October and early November 2026
- Full snapshot sends occurred for tank/beta/3cl/3d (~23.9 GB) and tank/beta/3cl/cnc (~13.7 GB) to new target filesystems
- Remote log path read: /var/log/syncoid/beta/3cl.log

## Concepts
- ZFS
- syncoid
- ZFS replication
- 存储监控

## Files
- `/var/log/syncoid/beta/3cl.log`

_Importance: 3 · Confidence: 1_
