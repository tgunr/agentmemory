---
type: CommandRun
title: Read macOS Reminders via RK Reminders Helper app
description: Terminal command launched helper app to query reminders for a specific calendar
resource: agentmemory://observation/obs_mxu58sxv_5d1fd8c84099
tags: ["macOS Reminders", "RK Reminders Helper app", "inter-process communication via temp JSON files", "calendar UUID", "reminders-kanban", "commandrun"]
timestamp: 2026-12-19T08:17:01.315258+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command launched the RK Reminders Helper macOS app to perform an inter-process read of reminders from a specific calendar. The app returned 86 reminders successfully, with three sample entries shown, all belonging to the "Shopping list" calendar. This demonstrates direct access to macOS Reminders data through a custom helper application.

## Facts
- Tool: terminal, duration 2213ms, exit code 0, no error
- App launched: $HOME/Library/Caches/reminders-kanban/helper/6965920350bbbded18820b3c130f12be9a1a3641ccac6470e1860cf3bbf0cc89/RK Reminders Helper.app
- Calendar UUID queried: 19535C84-513D-4AE7-89EB-0DEBB56A16C9
- Request format: JSON {"op":"read_many","calendarIds":["UUID"]} written to temp file, passed as app argument
- Response: ok True, error None, 86 reminders returned
- Sample reminders: "Beef stock", "Words or Worcestershire", "Lamb shank" — all in "Shopping list" calendar, priority 0, no due date or notes
- Command was flagged for heredoc script execution but auto-approved via saved 'always' approval

## Concepts
- macOS Reminders
- RK Reminders Helper app
- inter-process communication via temp JSON files
- calendar UUID
- reminders-kanban

## Files
- `$HOME/Library/Caches/reminders-kanban/helper/6965920350bbbded18820b3c130f12be9a1a3641ccac6470e1860cf3bbf0cc89/RK Reminders Helper.app`

_Importance: 5 · Confidence: 1_
