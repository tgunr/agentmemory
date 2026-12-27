---
type: file_edit
title: Fix zpool health parsing in backup-check-monthly.py
description: Changed zpool command and parsed tank pool status/capacity
resource: agentmemory://observation/obs_mtoitxw7_fed8d36880e8
tags: ["ZFS zpool", "backup health check", "command output parsing", "file_edit"]
timestamp: 2026-09-05T15:11:56.116755+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The check_tank function was updated to query the tank pool with an explicit column layout and parse the resulting fields correctly. It now reports whether the pool is ONLINE and includes its capacity percentage, improving backup health reporting.

## Facts
- File modified: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Replaced command with: ssh pve.root 'zpool list -H -o name,size,alloc,free,frag,cap,health tank 2>/dev/null'
- Health is now derived from parts[6] == "ONLINE" on the last output line
- Capacity percentage is now extracted as parts[5] and returned as used_pct
- Return value now includes used_pct in addition to healthy, details, and missing_parents

## Concepts
- ZFS zpool
- backup health check
- command output parsing

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
