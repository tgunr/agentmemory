---
type: FileRead
title: Monthly backup check script for pve.root
description: Python script in systems profile checking sanoid, syncoid, tank pool, rsync.net
resource: agentmemory://observation/obs_mxu7etne_877fd2022f3b
tags: ["backup monitoring", "sanoid", "syncoid", "ZFS tank pool", "rsync.net offsite", "fileread"]
timestamp: 2026-12-19T09:17:41.402917+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

Read the monthly backup system check script used for pve.root infrastructure. It aggregates health signals from sanoid, syncoid, tank pool, and rsync.net offsite storage, then notifies via macOS and himalaya email. The displayed portion covers sanoid, syncoid, and the start of tank checks; the rest was truncated.

## Facts
- File path: /home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Checks sanoid.timer active status and last autosnap per dataset (alpha/data, root, save, vz, www, photo)
- check_syncoid counts recent logs within 48h, CRITICAL errors within last 7 days, top 3 offending logs, in-progress syncoid-runner processes, and fresh zfs-send activity within 30 min
- check_tank parses zpool list for tank: ONLINE health, used percent, and missing_parents via check_missing_parents()
- Sends macOS notification and email via himalaya with status
- Output was truncated; remainder of file not shown

## Concepts
- backup monitoring
- sanoid
- syncoid
- ZFS tank pool
- rsync.net offsite

## Files
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
