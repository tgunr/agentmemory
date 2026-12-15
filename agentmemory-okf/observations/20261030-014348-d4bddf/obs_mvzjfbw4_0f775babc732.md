---
type: CommandRun
title: Verify Syncoid incremental replication progress
description: SSH into pve to check syncoid-fix log and media log status
resource: agentmemory://observation/obs_mvzjfbw4_0f775babc732
tags: ["ZFS replication", "syncoid", "incremental backup", "commandrun"]
timestamp: 2026-11-02T17:33:26.636572+00:00
source: agentmemory
session_id: 20261030_014348_d4bddf
importance: 5
confidence: 1
---
# Summary

The command executed an SSH remote session to inspect the status of syncoid replication jobs. The logs confirm that incremental transfers are currently in progress for both photoprism and pictures datasets.

## Facts
- Host: pve (Mon Nov 2 11:33:26 AM CST 2026)
- Syncoid runner beta/ai last ran: Mon Nov 2 11:09:46 AM CST 2026
- Syncoid runner alpha/media last ran: Mon Nov 2 11:10:08 AM CST 2026
- alpha/media/photoprism is sending ~4 KB of incremental data
- alpha/media/pictures is sending ~70.5 GB of incremental data

## Concepts
- ZFS replication
- syncoid
- incremental backup

## Files
- `/root/syncoid-fix-20261102.log`
- `/var/log/syncoid/alpha/media.log`

_Importance: 5 · Confidence: 1_
