---
type: file_edit
title: Simplify shell escaping in check_syncoid SSH commands
description: backup-check-monthly.py
resource: agentmemory://observation/obs_mtoizel4_5d9627670a65
tags: ["shell escaping", "SSH remote commands", "syncoid monitoring", "Python string escaping", "file_edit"]
timestamp: 2026-09-05T15:16:11.028272+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A patch updated the check_syncoid() function in backup-check-monthly.py to fix over-escaped double quotes in SSH commands executed on pve.root. The err_script was converted from a triple-quoted string to a regular string, and an outdated comment about newest-first log scanning was removed. All four remote shell invocations now use consistent single-level escaping.

## Facts
- Modified /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Changed check_syncoid() SSH command escaping from triple-escaped \\\\\\\" to single-escaped \\\" in find commands
- Replaced triple-quoted err_script string with regular single-quoted string
- Removed comment about newest-first scan and tail early stopping on clean logs
- Lint check passed with status ok

## Concepts
- shell escaping
- SSH remote commands
- syncoid monitoring
- Python string escaping

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
