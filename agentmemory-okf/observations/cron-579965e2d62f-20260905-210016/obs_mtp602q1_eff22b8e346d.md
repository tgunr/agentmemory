---
type: CommandRun
title: Investigate calendar system files and processes
description: Exploring ~/Library/Calendars and running processes related to calendar
resource: agentmemory://observation/obs_mtp602q1_eff22b8e346d
tags: ["macOS CalendarDaemon", "XPCService", "process inspection", "commandrun"]
timestamp: 2026-09-06T02:00:33.479234+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260905_210016
importance: 2
confidence: 1
---
# Summary

The user executed a diagnostic command to inspect the local calendar directory, identify the 'calendar' binary, and list related running processes. This was done to understand the environment's calendar-related services and file structure.

## Facts
- The command 'calendar' points to /usr/bin/calendar
- Active processes include 'calaccessd' (CalendarDaemon) and 'CalendarIntentsExtension'
- A ripgrep (rg) process is currently searching for '*calendar*' in /Users/davec

## Concepts
- macOS CalendarDaemon
- XPCService
- process inspection

## Files
- `~/Library/Calendars/`

_Importance: 2 · Confidence: 1_
