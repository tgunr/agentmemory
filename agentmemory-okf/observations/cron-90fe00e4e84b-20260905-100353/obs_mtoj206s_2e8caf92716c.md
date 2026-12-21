---
type: file_edit
title: Added top offending logs detection to backup check script
description: backup-check-monthly.py patch
resource: agentmemory://observation/obs_mtoj206s_2e8caf92716c
tags: ["shell script remote execution via ssh", "log file error counting with grep/awk", "Python subprocess run() calls", "backup monitoring script", "file_edit"]
timestamp: 2026-09-05T15:18:12.337858+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A patch added two lines to backup-check-monthly.py that execute a remote script to find the top 3 log files with CRITICAL errors over the last 7 days, so the email report can name the specific culprit logs rather than just reporting a total count.

## Facts
- Added top_script and top_raw lines to identify the top 3 log files with CRITICAL errors in the last 7 days
- Uses ssh pve.remote find/grep/sort/awk pipeline to count CRITICAL occurrences per log file
- Patch applied to /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- Lint status: ok, patch success: true
- New code runs after the existing errors_raw count and before in_progress check

## Concepts
- shell script remote execution via ssh
- log file error counting with grep/awk
- Python subprocess run() calls
- backup monitoring script

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
