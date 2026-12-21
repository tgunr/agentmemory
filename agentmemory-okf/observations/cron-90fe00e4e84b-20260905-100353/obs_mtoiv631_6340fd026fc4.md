---
type: CommandRun
title: Inspect backup-check-monthly.py around safe_msg and osascript call
description: Verified byte-level content of lines ~78-97 and quoted the subprocess invocation
resource: agentmemory://observation/obs_mtoiv631_6340fd026fc4
tags: ["subprocess.run with argv list", "osascript notifications", "shell injection avoidance", "string escaping", "od byte inspection", "commandrun"]
timestamp: 2026-09-05T15:12:53.386883+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 4
confidence: 1
---
# Summary

The agent inspected the macOS notification helper in backup-check-monthly.py using od -c to confirm exact bytes around the safe_msg construction and the osascript subprocess call. The output confirms osascript receives arguments as literal argv items (no shell interpolation) and that double quotes in message are escaped via replace before being passed as safe_msg. This matters for validating there is no shell-injection risk in the notification path.

## Facts
- Script path: /Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py
- The script imports subprocess as sp
- safe_msg = message.replace('"', '\\"') escapes double quotes in the message before display
- Line 91 comment: osascript args arrive as literal argv items — no shell interpolation, pass via argv.
- Line 92: r = sp.run(["osascript", scpt, title, safe_msg], capture_output=True, text=True)
- Line 93: return r.returncode == 0
- Command used `od -c` piped through grep to confirm exact whitespace/characters; exit code 0

## Concepts
- subprocess.run with argv list
- osascript notifications
- shell injection avoidance
- string escaping
- od byte inspection

## Files
- `/Users/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 4 · Confidence: 1_
