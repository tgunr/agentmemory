---
type: discovery
title: Fetched schemas for iMCP and Apple MCP tools
description: tool_describe returned parameter definitions for calendar, location, reminders, and mail tools
resource: agentmemory://observation/obs_mxhmkmb4_f3ba1b504262
tags: ["tool_describe", "MCP tool schemas", "iMCP calendar events", "Apple Reminders fetch", "Apple Mail MCP", "location_current", "calendar filtering", "discovery"]
timestamp: 2026-12-10T14:01:05.776985+00:00
source: agentmemory
session_id: local-5b98126d8998adf2b92ac9bf11ef6fa4b800f9afb144d54599a13dbddf530887
importance: 3
confidence: 1
---
# Summary

The agent inspected the input schemas for five MCP tools covering Apple Calendar, Reminders, Location, and Mail before using them. This clarifies the filtering options available for fetching calendar events, reminders, and mail operations, which will guide subsequent tool invocations in this cron task.

## Facts
- tool_describe called with names: mcp__iMCP__events_fetch, mcp__iMCP__calendars_list, mcp__iMCP__location_current, mcp__iMCP__reminders_fetch, mcp__apple_mcp__mail
- Call succeeded (is_error: false, status: ok) in 493ms; part of cron task cron:a9b330e497a5
- events_fetch params: availability (busy/free/tentative/unavailable), calendars (array; empty = all), end (date-time, default one week from start or one day if start date-only), hasAlarms (bool), includeAllDay (default true), isRecurring (bool), query (searches titles and locations), start (defaults to now), status (none/tentative/confirmed/canceled); all optional
- calendars_list takes no parameters
- location_current takes no parameters
- reminders_fetch params: completed (bool; omitted fetches all), start/end date-time range (date-only uses local midnight), lists (array; empty = all), query (searches reminder titles); all optional
- apple_mcp__mail params include operation enum: unread, search, send, mailboxes, accounts; optional account and mailbox; schema output truncated after mailbox field
- Timezone defaults to local time when omitted in date-time parameters

## Concepts
- tool_describe
- MCP tool schemas
- iMCP calendar events
- Apple Reminders fetch
- Apple Mail MCP
- location_current
- calendar filtering

_Importance: 3 · Confidence: 1_
