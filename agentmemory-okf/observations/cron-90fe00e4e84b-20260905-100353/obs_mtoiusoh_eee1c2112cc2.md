---
type: Error
title: Patch failure: Escape-drift detected
description: Failed to apply code changes to backup-check-monthly.py
resource: agentmemory://observation/obs_mtoiusoh_eee1c2112cc2
tags: ["escape-drift", "backslash escaping", "osascript", "shell interpolation", "error"]
timestamp: 2026-09-05T15:12:36.013065+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

An attempt to refactor the macOS notification logic using a temporary .scpt file failed. The error indicates the tool's input strings contained incorrect backslash counts compared to the disk content, and a full file read is required to fix the string matching.

## Facts
- The patch failed due to an "Escape-drift" error where backslash counts in the tool input did not match the actual file content.
- The `old_string` provided had excessive backslash escaping (JSON-escaped one extra time).
- Applying the patch as currently formatted would incorrectly double every backslash in the target file.
- The target file `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py` was only partially read via pagination, risking incorrect replacement.

## Concepts
- escape-drift
- backslash escaping
- osascript
- shell interpolation

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
