---
type: file_edit
title: Enhance backup check reporting logic
description: Updating backup-check-monthly.py with improved error detection and parsing
resource: agentmemory://observation/obs_mtoiuci1_85fe8c913401
tags: ["error reporting", "process monitoring", "ZFS tank monitoring", "string parsing", "sanoid/syncoid", "file_edit"]
timestamp: 2026-09-05T15:12:15.040241+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

The script was updated to provide more granular error reporting for Sanoid, Syncoid, ZFS tanks, and offsite rsync targets. It now includes logic to handle percentage strings and detect potential process hangs, making the monthly backup summary more actionable.

## Facts
- Added detection for hung syncoid processes (running but no log activity in 30m).
- Improved ZFS tank status reporting to include health and capacity thresholds (90%).
- Updated rsync/offsite reporting to handle string-based percentage parsing (e.g., '90%').
- Added a note clarifying that critical syncoid errors are limited to a 7-day window.

## Concepts
- error reporting
- process monitoring
- ZFS tank monitoring
- string parsing
- sanoid/syncoid

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
