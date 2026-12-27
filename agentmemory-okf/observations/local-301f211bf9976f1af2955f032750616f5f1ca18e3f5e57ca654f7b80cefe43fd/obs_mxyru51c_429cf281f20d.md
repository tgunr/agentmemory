---
type: CommandRun
title: List calendars via MCP calendars_list
description: Cron task returned 8 calendar entries across iCloud, Google, and other sources
resource: agentmemory://observation/obs_mxyru51c_429cf281f20d
tags: ["calendar integration", "MCP tool", "cron scheduling", "calendar sources", "commandrun"]
timestamp: 2026-12-22T14:00:33.024751+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

The calendars_list MCP tool was invoked as part of a cron task and successfully returned 8 calendar sources across iCloud, Google, carltontechconsulting@gmail.com, and Other. Most calendars are editable except Google Holidays in United States and Other Birthdays. The operation completed in 87ms with no errors.

## Facts
- Tool mcp__iMCP__calendars_list executed successfully in 87ms with no error
- Returned 8 calendar entries from sources: carltontechconsulting@gmail.com, iCloud, Google, and Other
- iCloud calendars: Ranch, CTC, Family, Personal (all editable)
- Google calendars: Holidays in United States (not editable), davec@carltontc.com (editable)
- Other calendar: Birthdays (not editable); carltontechconsulting@gmail.com calendar is editable
- Task ID indicates a cron-scheduled job: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c

## Concepts
- calendar integration
- MCP tool
- cron scheduling
- calendar sources

_Importance: 3 · Confidence: 1_
