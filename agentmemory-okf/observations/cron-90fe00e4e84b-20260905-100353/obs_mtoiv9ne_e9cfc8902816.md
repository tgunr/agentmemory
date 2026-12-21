---
type: file_edit
title: Remove unnecessary quote-escaping before osascript call
description: backup-check-monthly.py: pass message unescaped since osascript takes literal argv items
resource: agentmemory://observation/obs_mtoiv9ne_e9cfc8902816
tags: ["AppleScript/osascript invocation", "subprocess argv without shell", "quote escaping bug fix", "macOS notifications from Python", "file_edit"]
timestamp: 2026-09-05T15:12:58.006873+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

Fixed a double-escaping concern in the macOS notification helper of the monthly backup check script. Because osascript receives parameters as literal argv items with no shell involved, manually escaping quotes corrupted the message text; the raw message is now passed directly. Lint passed after the change.

## Facts
- Removed `safe_msg = message.replace('"', '\\"')` in /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- sp.run now passes `message` directly to osascript as argv item, not shell-interpolated
- Comment updated: osascript args arrive as literal argv items — no shell interpolation or escaping needed
- Function writes AppleScript to file (open(scpt, "w")) then invokes osascript with [scpt, title, message]
- Lint passed; function returns True when returncode == 0
- Next function in file is send_email(subject, body)

## Concepts
- AppleScript/osascript invocation
- subprocess argv without shell
- quote escaping bug fix
- macOS notifications from Python

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
