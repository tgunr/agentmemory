---
type: file_edit
title: Refactor syncoid health check logic
description: Improving error detection and adding hang detection for syncoid logs
resource: agentmemory://observation/obs_mtoiu2q7_a14fbaa901cf
tags: ["log rotation mitigation", "hang detection", "zfs-send", "syncoid", "shell scripting", "file_edit"]
timestamp: 2026-09-05T15:12:02.369851+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 6
confidence: 1
---
# Summary

The check_syncoid function was updated to prevent false positives from old log entries by limiting error scans to the last 7 days. It also introduced a liveness check to ensure data is actively being sent via zfs-send.

## Facts
- Replaced global grep for CRITICAL errors with a time-bounded (7-day) find/grep loop to avoid counting historical errors in append-only logs.
- Added a new metric 'fresh_send' that checks if any syncoid logs have been modified within the last 30 minutes to detect hung processes.
- Updated the 'recent_logs' query to use minutes (-2880) instead of hours (-48h) for consistency.
- The logic uses SSH to remote into 'pve.root' to execute shell commands.

## Concepts
- log rotation mitigation
- hang detection
- zfs-send
- syncoid
- shell scripting

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_
