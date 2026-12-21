---
type: FileRead
title: Listed 8 calendars via iMCP calendars_list
description: Cron task succeeded in 27ms; returned editable and read-only calendars across iCloud, Google, and Other sources
resource: agentmemory://observation/obs_mxgz1jya_1243d9e74e63
tags: ["calendar enumeration", "iCalendar / calendar list", "iMCP calendars_list", "iCloud calendars", "Google Calendar", "read-only vs editable calendars", "cron scheduled task", "fileread"]
timestamp: 2026-12-10T03:02:25.090906+00:00
source: agentmemory
session_id: local-a75e09a4f5eb2de7d7142f264ea3622c599e350867381ac45019e3c75a8a6336
importance: 2
confidence: 1
---
# Summary

A scheduled cron run called the iMCP calendars_list tool to enumerate available calendars. It returned six editable calendars (Personal, Family, Ranch, CTC on iCloud; davec@carltontc.com on Google; a Gmail-sourced calendar) plus two non-editable ones (Birthdays, US Holidays). This inventory is useful for knowing which calendar titles can be targeted for event reads/writes.

## Facts
- Tool: mcp__iMCP__calendars_list, status ok, duration 27ms, no error
- Editable calendars: "carltontechconsulting@gmail.com" (light teal, source carltontechconsulting@gmail.com), "Ranch" (orange, iCloud), "CTC" (red, iCloud), "Family" (magenta, iCloud), "Personal" (azure, iCloud), "davec@carltontc.com" (azure, Google)
- Read-only calendars: "Birthdays" (azure, source Other), "Holidays in United States" (blue, source Google)
- All calendars have isSubscribed=false
- Invoked under cron task id cron:579965e2d62f:d3497af9d69c431a90314d0d5c324cf7

## Concepts
- calendar enumeration
- iCalendar / calendar list
- iMCP calendars_list
- iCloud calendars
- Google Calendar
- read-only vs editable calendars
- cron scheduled task

_Importance: 2 · Confidence: 1_
