---
type: discovery
title: Tool schemas discovered for iMCP calendar and location tools
description: Cron task inspected schemas of three iMCP MCP tools
resource: agentmemory://observation/obs_mxgz1g71_36dd1a97aa98
tags: ["iMCP", "MCP tool discovery", "calendar events API", "tool schema inspection", "discovery"]
timestamp: 2026-12-10T03:02:20.221461+00:00
source: agentmemory
session_id: local-a75e09a4f5eb2de7d7142f264ea3622c599e350867381ac45019e3c75a8a6336
importance: 3
confidence: 1
---
# Summary

A cron-scheduled task described the available iMCP calendar and location tools to learn their parameter schemas before use. The events_fetch tool supports flexible filtering by date range, calendar, status, availability, alarms, recurrence, and free-text query. The two list/location tools take no parameters, confirming they are simple no-argument queries.

## Facts
- tool_describe returned schemas for mcp__iMCP__events_fetch, mcp__iMCP__calendars_list, and mcp__iMCP__location_current
- events_fetch parameters: availability (busy|free|tentative|unavailable), calendars (array of names; empty fetches all), start/end (date-time strings, timezone optional, local assumed), hasAlarms (boolean), includeAllDay (boolean, default true), isRecurring (boolean), query (text search in titles and locations), status (none|tentative|confirmed|canceled); no required params
- events_fetch defaults: start defaults to now, end defaults to one week from start (one day if start is date-only); if end is date-only and start omitted, uses end's local midnight
- calendars_list and location_current take empty object parameters
- Call succeeded in 528ms with no error

## Concepts
- iMCP
- MCP tool discovery
- calendar events API
- tool schema inspection

_Importance: 3 · Confidence: 1_
