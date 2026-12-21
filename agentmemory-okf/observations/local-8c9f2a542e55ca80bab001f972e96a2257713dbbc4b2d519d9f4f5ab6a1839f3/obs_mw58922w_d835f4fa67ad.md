---
type: file_write
title: Write ZFS snapshot pruning shell script
description: Created /tmp/prune-snaps.sh for pruning stale snapshots on rsync.net data1 pool
resource: agentmemory://observation/obs_mw58922w_d835f4fa67ad
tags: ["ZFS snapshot management", "shell script automation", "backup pruning", "file_write"]
timestamp: 2026-11-06T17:07:15.269403+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 5
confidence: 1
---
# Summary

A shell script was written to prune stale ZFS snapshots on the rsync.net offsite data1 pool. It retains only the newest snapshot on the abandoned data1/home dataset and destroys two specific stale snapshots on data1/data, logging all actions with timestamps to /tmp/prune-snaps.log.

## Facts
- Script written to /tmp/prune-snaps.sh (resolved to /private/tmp/prune-snaps.sh), 1171 bytes, verified
- Prunes stale ZFS snapshots on rsync.net offsite account pool data1
- Keeps only newest snapshot on abandoned data1/home dataset since 2022
- Destroys specific stale snapshots: data1/data@zrep_000000 and data1/data@syncoid_pro.lan_2020-03-06:07:14:47
- Logs all operations with timestamps to /tmp/prune-snaps.log
- Lint skipped for .sh files

## Concepts
- ZFS snapshot management
- shell script automation
- backup pruning

## Files
- `/tmp/prune-snaps.sh`

_Importance: 5 · Confidence: 1_
