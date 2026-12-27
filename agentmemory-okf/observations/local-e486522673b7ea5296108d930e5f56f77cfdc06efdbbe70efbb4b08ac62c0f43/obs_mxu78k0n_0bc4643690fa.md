---
type: FileRead
title: Read backup-check-monthly.py (lines 8-65)
description: Partial view of the monthly backup health check script
resource: agentmemory://observation/obs_mxu78k0n_0bc4643690fa
tags: ["Python", "backup monitoring", "ZFS", "sanoid", "syncoid", "zpool", "SSH", "fileread"]
timestamp: 2026-12-19T09:12:48.983930+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

The read returned the first portion of the monthly backup checker, including SSH and ZFS helper logic plus checks for Sanoid, Syncoid, and tank pool health. The view ends mid-way through check_missing_parents, so the remainder of the script was not visible.

## Facts
- File: /home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Lines 8-14 define HOST, ON_PVE, SSH_PVE, and OFFSITE_KEY.
- check_sanoid verifies sanoid.timer activity and lists recent autosnap entries for alpha datasets.
- check_syncoid counts recent sync logs, CRITICAL errors in the last 7 days, top offending logs, in-progress syncoid-runner processes, and fresh zfs-send activity within 30 minutes.
- check_tank parses zpool list output for tank health and capacity and calls check_missing_parents.
- The displayed output ends partway through check_missing_parents, so later reporting logic is not shown.

## Concepts
- Python
- backup monitoring
- ZFS
- sanoid
- syncoid
- zpool
- SSH

## Files
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 3 · Confidence: 1_
