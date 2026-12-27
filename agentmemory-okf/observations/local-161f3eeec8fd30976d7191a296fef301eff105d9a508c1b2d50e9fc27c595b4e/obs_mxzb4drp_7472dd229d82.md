---
type: CommandRun
title: Calendar listing returned 8 sources from iCloud, Google, and Other
description: mcp__iMCP__calendars_list executed successfully in 71ms
resource: agentmemory://observation/obs_mxzb4drp_7472dd229d82
tags: ["calendar listing", "iCloud calendar", "Google calendar", "commandrun"]
timestamp: 2026-12-22T23:00:23.605415+00:00
source: agentmemory
session_id: local-161f3eeec8fd30976d7191a296fef301eff105d9a508c1b2d50e9fc27c595b4e
importance: 2
confidence: 1
---
# Summary

The calendar listing tool successfully retrieved 8 calendar sources spanning iCloud, Google, and Other providers. Personal calendars (Ranch, CTC, Family, Personal) and shared Google calendars are editable, while system calendars for US Holidays and Birthdays are read-only. This provides the available calendar inventory for scheduling operations.

## Facts
- Tool: mcp__iMCP__calendars_list, status: ok, duration: 71ms, no error
- 8 calendars returned: carltontechconsulting@gmail.com, Ranch, CTC, Family, Personal, Holidays in United States, Birthdays, davec@carltontc.com
- Sources include iCloud (Ranch, CTC, Family, Personal), Google (Holidays in United States, davec@carltontc.com), Other (Birthdays), and carltontechconsulting@gmail.com
- Holidays in United States and Birthdays are read-only (isEditable: false)

## Concepts
- calendar listing
- iCloud calendar
- Google calendar

_Importance: 2 · Confidence: 1_
