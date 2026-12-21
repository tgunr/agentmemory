---
type: discovery
title: MCP tool schemas for calendar, location, and mail
description: tool_describe call for 4 MCP tools during cron task a9b330e497a5
resource: agentmemory://observation/obs_mxg74r9z_f897edf8bfc5
tags: ["MCP tool schema discovery", "calendar event filtering", "Apple Calendar API", "location services", "mail integration", "cron scheduling", "discovery"]
timestamp: 2026-12-09T14:01:05.303146+00:00
source: agentmemory
session_id: local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8
importance: 5
confidence: 1
---
# Summary

The agent inspected the schemas of four MCP tools covering calendar events, location, Apple Calendar, and Apple Mail in preparation for a scheduled task. This discovery established available parameters and operations before executing calendar, location, and mail lookups.

## Facts
- tool_describe returned schemas for mcp__iMCP__events_fetch, mcp__iMCP__location_current, mcp__apple_mcp__calendar, and mcp__apple_mcp__mail
- mcp__iMCP__events_fetch filters events by calendars, start/end dates, query text, availability, status, hasAlarms, includeAllDay, and isRecurring
- mcp__apple_mcp__calendar supports operations search, open, list, and create with fields for title, startDate, endDate, location, notes, isAllDay, and calendarName
- mcp__iMCP__location_current takes no parameters and returns the user's current location
- The call completed in 1115 ms with status ok and no error; task_id cron:a9b330e497a5:19fd5b6ae34b442bbd89f8cec14526fe, tool_call_id call_50a054dfbd504fb9b3e9ecacb4caf013

## Concepts
- MCP tool schema discovery
- calendar event filtering
- Apple Calendar API
- location services
- mail integration
- cron scheduling

_Importance: 5 · Confidence: 1_
