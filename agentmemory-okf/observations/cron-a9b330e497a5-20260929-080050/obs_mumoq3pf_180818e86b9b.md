---
type: discovery
title: Discovered iMCP calendar and location tool schemas
description: Tool schema lookup for events_fetch and location_current via tool_describe
resource: agentmemory://observation/obs_mumoq3pf_180818e86b9b
tags: ["MCP tool schemas", "iMCP", "calendar event query", "current location lookup", "discovery"]
timestamp: 2026-09-29T13:01:04.700883+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_080050
importance: 3
confidence: 1
---
# Summary

Inspected the schemas of two iMCP tools to learn their capabilities before use: a calendar event fetcher with rich filtering (time range, text query, calendar, availability, status, recurrence, alarms, all-day) and a parameterless current-location lookup. This informs how to properly query calendar and location data.

## Facts
- mcp__iMCP__events_fetch: gets calendar events with flexible filtering; all parameters optional
- events_fetch params: start/end (date-time, local time if timezone omitted; end defaults to one week from start, or one day if start is date-only; start defaults to now, or end's local midnight if end is date-only), query (text search in event titles and locations), calendars (array of calendar names; empty fetches all), availability (busy|free|tentative|unavailable), status (none|tentative|confirmed|canceled), isRecurring (boolean), hasAlarms (boolean), includeAllDay (boolean, default true)
- mcp__iMCP__location_current: takes no parameters, returns the user's current location
- Both tools belong to the iMCP MCP server

## Concepts
- MCP tool schemas
- iMCP
- calendar event query
- current location lookup

_Importance: 3 · Confidence: 1_
