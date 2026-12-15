---
type: CommandRun
title: List Calendar directory contents
description: Exploring ~/Library/Calendars/ for data
resource: agentmemory://observation/obs_mto6f5ct_c16c14e0f3d9
tags: ["macOS file system", "iCalendar", "CalDAV", "commandrun"]
timestamp: 2026-09-05T09:24:30.554800+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260905_042408
importance: 2
confidence: 1
---
# Summary

The agent attempted to locate calendar data by listing the contents of the ~/Library/Calendars directory and searching for .caldav and .ics files. The command returned no significant files, suggesting calendar data might be stored elsewhere or the directory is empty.

## Facts
- The directory ~/Library/Calendars/ is present but appears empty or contains only hidden system files.
- No .caldav directories or .ics files were found in the initial search.
- The user's home directory is /Users/davec.

## Concepts
- macOS file system
- iCalendar
- CalDAV

## Files
- `~/Library/Calendars/`

_Importance: 2 · Confidence: 1_
