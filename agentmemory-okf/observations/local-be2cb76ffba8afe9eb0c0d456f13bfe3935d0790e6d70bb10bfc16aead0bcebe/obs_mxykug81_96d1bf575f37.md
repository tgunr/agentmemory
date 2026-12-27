---
type: CommandRun
title: ZFS snapshot inspection for projects directory
description: Checked /home/davec/.zfs/snapshot/ for 2026-12-22 snapshots containing projects dir
resource: agentmemory://observation/obs_mxykug81_96d1bf575f37
tags: ["ZFS snapshots", "filesystem backup inspection", "commandrun"]
timestamp: 2026-12-22T10:44:50.209337+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inspect ZFS snapshots under /home/davec/.zfs/snapshot/, filtering for December 22, 2026 snapshots and checking which ones contain a projects directory. Only the 10:15 and 10:30 frequently snapshots have the projects directory, indicating it may have been created or snapshotted between 10:00 and 10:15.

## Facts
- Command listed ZFS snapshots and checked for projects directory in 2026-12-22 snapshots
- Only autosnap_2026-12-22_10:15:01_frequently and autosnap_2026-12-22_10:30:05_frequently contain a projects directory
- Earlier snapshots (09:30, 09:45, 10:00 frequently/hourly) lack the projects directory
- projects directory permissions: drwxrwxr-x, owner davec:davec
- Exit code 0, no error

## Concepts
- ZFS snapshots
- filesystem backup inspection

## Files
- `/home/davec/.zfs/snapshot/`

_Importance: 3 · Confidence: 1_
