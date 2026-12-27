---
type: CommandRun
title: Monthly backup health check executed
description: backup-check-monthly.py reports critical syncoid errors
resource: agentmemory://observation/obs_mtoj97cw_b69b5ffa38af
tags: ["backup monitoring", "ZFS replication", "syncoid errors", "himalaya SMTP", "commandrun"]
timestamp: 2026-09-05T15:23:48.215377+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The monthly backup monitoring script ran successfully and reported that Sanoid is active with the ZFS tank pool online at 50% capacity. It identified 1,462,163 critical syncoid errors over the last 7 days as a problem and sent an alert email via himalaya SMTP to davec@polymicro.net.

## Facts
- Script executed at /Users/davec/.hermes/profiles/systems/scripts with exit code 0
- Sanoid status: ACTIVE
- Syncoid: 1,462,163 errors in last 7 days, 1 process running
- ZFS tank pool: ONLINE at 50% capacity
- Offsite backup: OK at 76% capacity
- Problem: 1,462,163 critical syncoid errors (last 7d)
- Alert email sent via himalaya SMTP to davec@polymicro.net

## Concepts
- backup monitoring
- ZFS replication
- syncoid errors
- himalaya SMTP

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
