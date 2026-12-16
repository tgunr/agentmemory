---
type: Error
title: Patch failure due to escape-drift
description: Failed to update macOS notification logic in backup script
resource: agentmemory://observation/obs_mtoiumlk_111d92e13e47
tags: ["escape-drift", "AppleScript (osascript)", "backslash escaping", "macOS notification", "error"]
timestamp: 2026-09-05T15:12:28.134072+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

An attempt to refactor the `send_macos_notification` function to use a temporary `.scpt` file instead of a shell command failed. The error was caused by a mismatch in backslash escaping between the provided `old_string` and the actual file content. A full file read is required to fix the escaping drift.

## Facts
- The patch attempt failed because the `old_string` contained incorrect backslash counts due to over-escaping in the tool call.
- Applying the patch verbatim would have doubled the number of backslashes in the target file.
- The script `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py` was last read using pagination, meaning the full content is not currently in memory.

## Concepts
- escape-drift
- AppleScript (osascript)
- backslash escaping
- macOS notification

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 5 · Confidence: 1_
