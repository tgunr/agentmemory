---
type: CommandRun
title: Query macOS Reminders lists via RK Reminders Helper app
description: Terminal command sent {"op":"lists"} to helper app and received 6 reminder lists
resource: agentmemory://observation/obs_mxu4gblk_f3ffed70a407
tags: ["macOS Reminders", "inter-process communication", "reminder lists", "commandrun"]
timestamp: 2026-12-19T07:54:52.472469+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command launched RK Reminders Helper.app on macOS to query available reminder lists via JSON IPC. The app returned 6 lists including Reminders, Shopping list, Hardware List, Shop, Ranch, and Reminder, each with a UUID, color hex, and writable flag. This confirms the helper app mechanism works for reading Reminders data.

## Facts
- Tool: terminal, ran on user device with 120s timeout, duration 1265ms
- Target app: $HOME/Library/Caches/reminders-kanban/helper/6965920350bbbded18820b3c130f12be9a1a3641ccac6470e1860cf3bbf0cc89/RK Reminders Helper.app
- Operation: wrote {"op":"lists"} to a temp request.json, launched app with --args, polled for response.json
- Result: ok=true, 6 reminder lists returned with id, title, color, writable fields
- Lists: Reminders (#007AFF), Shopping list (#FECF0F), Hardware List (#007AFF), Shop (#D783FF), Ranch (#935100), Reminder (#FEFC78)
- Exit code: 0, no error

## Concepts
- macOS Reminders
- inter-process communication
- reminder lists

## Files
- `$HOME/Library/Caches/reminders-kanban/helper/6965920350bbbded18820b3c130f12be9a1a3641ccac6470e1860cf3bbf0cc89/RK Reminders Helper.app`

_Importance: 5 · Confidence: 1_
