---
type: CommandRun
title: Monthly backup check: 1 critical syncoid error in 7d
description: backup-check-monthly.py completed with rc=0 but reported a problem
resource: agentmemory://observation/obs_mxu7h97m_73756da77c6e
tags: ["backup monitoring", "sanoid", "syncoid", "ZFS tank", "offsite backup", "notify-send", "commandrun"]
timestamp: 2026-12-19T09:19:34.882069+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

The monthly backup health check completed successfully but flagged one critical syncoid error within the last 7 days, while Sanoid, the tank, and offsite storage all reported healthy. The desktop notification path failed due to a freedesktop Notifications service timeout, so the alert was only written to syslog (which showed no record in the tail). The syncoid error warrants investigation of recent replication logs.

## Facts
- Script: ~/.hermes/profiles/systems/scripts/backup-check-monthly.py ran 2026-12-19 03:18
- Sanoid status: ACTIVE
- Syncoid: 1 errors in last 7 days, 0 running, log active in last 30 minutes (Y)
- Tank (ZFS): ONLINE, 68% full
- Offsite backup: OK, 32% full
- Problems: 1 critical syncoid errors (last 7d)
- notify-send unavailable (freedesktop Notifications service timeout); alert written to syslog instead
- Script exit code: 0; journalctl tail returned no syslog record lines

## Concepts
- backup monitoring
- sanoid
- syncoid
- ZFS tank
- offsite backup
- notify-send

## Files
- `~/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_
