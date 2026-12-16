---
type: FileRead
title: Read backup check script
description: Inspecting backup-check-monthly.py logic
resource: agentmemory://observation/obs_mtoiuhug_28f48e28b184
tags: ["backup monitoring", "sanoid/syncoid", "ZFS health check", "Python scripting", "system notifications", "fileread"]
timestamp: 2026-09-05T15:12:21.973522+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

The user is examining the logic of a monthly backup monitoring script. The code checks various system components (sanoid, syncoid, ZFS, rsync) and triggers notifications if any health checks fail or thresholds are exceeded.

## Facts
- Script monitors sanoid, syncoid, ZFS tank status, and rsync offsite connectivity.
- Detects issues such as inactive sanoid timers, syncoid critical errors, high disk usage (>= 90%), and unreachable offsite nodes.
- Sends alerts via macOS notifications and email (himalaya).
- Uses a 'problems' list to aggregate issues for the email subject and body.

## Concepts
- backup monitoring
- sanoid/syncoid
- ZFS health check
- Python scripting
- system notifications

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
