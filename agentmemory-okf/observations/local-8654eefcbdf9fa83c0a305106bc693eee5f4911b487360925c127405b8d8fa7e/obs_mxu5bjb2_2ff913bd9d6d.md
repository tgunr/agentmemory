---
type: CommandRun
title: Listed macOS Reminders lists via RK Reminders Helper IPC
description: Terminal command on user device, 1497ms, exit code 0
resource: agentmemory://observation/obs_mxu5bjb2_2ff913bd9d6d
tags: ["Reminders IPC", "macOS Reminders 列表", "helper app communication", "commandrun"]
timestamp: 2026-12-19T08:19:08.798684+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command used IPC with RK Reminders Helper.app to enumerate all macOS Reminders lists. The operation succeeded, returning 16 lists with their UUIDs, titles, and writable status (all writable). The command was auto-approved due to a prior user-approved 'always' rule for heredoc script execution.

## Facts
- Sent {"op":"lists"} request to RK Reminders Helper.app via open -n --args with request/response JSON files
- Retrieved 16 Reminder lists, all with writable: True
- List IDs and titles include: 3C8C2A71 "Reminders", 19535C84 "Shopping list", 38A39C92 "Hardware List", 214CA404 "Shop", 636E3C79 "Ranch", C200FBC4 "Reminders", 9C4CD82A "gCodeGen", C9FF92B1 "Systems", AB3F1AF3 "Hermes Unfinished", 1DC8E936 "CTC", 31372804 "Alan", 600C498A "Deck: CTC Business", F1039CC2 "Deck: Ranch", E787F07F "Costco", 6DEB977F "House"
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' approval
- App path: ~/Library/Caches/reminders-kanban/helper/6965920350bbbded.../RK Reminders Helper.app

## Concepts
- Reminders IPC
- macOS Reminders 列表
- helper app communication

## Files
- `$HOME/Library/Caches/reminders-kanban/helper/6965920350bbbded18820b3c130f12be9a1a3641ccac6470e1860cf3bbf0cc89/RK Reminders Helper.app`

_Importance: 5 · Confidence: 1_
