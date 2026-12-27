---
type: CommandRun
title: mini-reminders.py lists Systems reminders
description: Terminal command run in /home/davec with 3406ms duration
resource: agentmemory://observation/obs_mxu5dm5v_0de99e9dd72e
tags: ["mini-reminders.py", "task management CLI", "Apple Reminders", "リマインダー", "commandrun"]
timestamp: 2026-12-19T08:20:45.811488+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A terminal command executed the mini-reminders.py script to enumerate reminder lists and read the first 4 items from the Systems list. The output revealed 31 total reminders, including one with a due date of December 24, 2026 to remove ~/data/agentmemory/data on Mini. The command triggered an approval flag for -c script execution but was auto-approved under a pre-existing 'always' rule.

## Facts
- Command used ~/.hermes/scripts/mini-reminders.py to list all reminder lists and read the "Systems" list (UUID: C9FF92B1-1673-4CF9-A154-C3EC1927BC79)
- Systems list contains 31 reminders
- First 4 reminders: "Fix rsyncz" (no due date), "Remove ~/data/agentmemory/data on Mini" (due 2026-12-24), "setup syncoid to rsync.net" (no due date), "Compile Buster" (no due date)
- Command was flagged for script execution via -e/-c flag and auto-approved by a saved 'always' approval
- Exit code 0, no error, status ok

## Concepts
- mini-reminders.py
- task management CLI
- Apple Reminders
- リマインダー

## Files
- `~/.hermes/scripts/mini-reminders.py`

_Importance: 4 · Confidence: 1_
