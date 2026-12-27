---
type: CommandRun
title: Compare Time Machine sparse bundle band freshness: source vs destination
description: SSH to 10.1.2.1 checking /tmpool vs /tank backup replication state
resource: agentmemory://observation/obs_mxg621mv_ef805f66c489
tags: ["Time Machine sparsebundle", "backup replication lag", "rsync", "commandrun"]
timestamp: 2026-12-09T13:30:59.143894+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 4
confidence: 1
---
# Summary

Checked replication lag between Time Machine sparse bundle source and destination for two machines. The iMacM1 backup is fully in sync, but the pro backup's destination newest band is about 28 minutes older than source, indicating an incomplete or stalled rsync replication.

## Facts
- Current server time: Wed Dec 9 07:30:58 AM CST 2026
- pro sparsebundle: source newest band 2026-12-09 07:18, destination newest band 2026-12-09 06:50 (destination lagging ~28 minutes)
- iMacM1 sparsebundle: source newest band 2026-12-09 06:42, destination newest band 2026-12-09 06:42 (in sync)
- pro plist mtimes: MachineID 06:47, Results 05:54, SnapshotHistory 06:48, Info 06:47
- iMacM1 plist mtimes: MachineID 06:40, Results 10:39, SnapshotHistory 06:42, Info 06:41
- Source path: /tmpool/timemachine/{pro,iMacM1}.sparsebundle/bands; destination path: /tank/backup/{pro,iMacM1}.sparsebundle/bands

## Concepts
- Time Machine sparsebundle
- backup replication lag
- rsync

## Files
- `/tmpool/timemachine/pro.sparsebundle/bands`
- `/tmpool/timemachine/iMacM1.sparsebundle/bands`
- `/tank/backup/pro.sparsebundle/bands`
- `/tank/backup/iMacM1.sparsebundle/bands`

_Importance: 4 · Confidence: 1_
