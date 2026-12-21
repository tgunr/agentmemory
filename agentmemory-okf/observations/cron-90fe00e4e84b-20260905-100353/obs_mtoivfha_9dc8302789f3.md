---
type: FileRead
title: Read monthly backup check script
description: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
resource: agentmemory://observation/obs_mtoivfha_9dc8302789f3
tags: ["backup monitoring script", "ZFS pool health check", "sanoid syncoid monitoring", "remote SSH execution", "macOS notification", "himalaya email", "fileread"]
timestamp: 2026-09-05T15:13:05.561695+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

Read a Python backup monitoring script that checks ZFS pool health, sanoid/syncoid status, and offsite replication on pve.root. The script reports results via macOS notification and himalaya email. The active offsite target has migrated from backup@rsync.net to syncoid.polymicro.net data1 pool.

## Facts
- Script performs monthly backup system checks for pve.root
- Checks sanoid.timer status, syncoid logs/errors, tank zpool health, and rsync.net offsite storage
- Active offsite target is syncoid.polymicro.net data1 pool; legacy backup@rsync.net is no longer a destination
- Sends macOS notification and email via himalaya with status
- Key functions: check_sanoid(), check_syncoid(), check_tank(), check_missing_parents(), check_rsync_net()
- All remote checks run via SSH to pve.root

## Concepts
- backup monitoring script
- ZFS pool health check
- sanoid syncoid monitoring
- remote SSH execution
- macOS notification
- himalaya email

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 3 · Confidence: 1_
