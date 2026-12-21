---
type: discovery
title: Schema of iMCP calendar, location, and reminders tools
description: tool_describe returned parameter schemas for three iMCP tools
resource: agentmemory://observation/obs_mwuri0p2_608c84f22f2e
tags: ["iMCP tool schemas", "tool_describe introspection", "calendar event query", "reminders query", "current location lookup", "date-time filter parameters", "discovery"]
timestamp: 2026-11-24T14:00:20.486898+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 3
confidence: 1
---
# Summary

A scheduled cron task introspected three iMCP tools before using them: calendar event fetching, current location, and reminders fetching. The returned schemas show all filters are optional, with sensible local-time defaults for date ranges, enabling calendar/reminder queries plus location-aware context in later calls.

## Facts
- mcp__iMCP__events_fetch: "Get events from the calendar with flexible filtering options"; optional params: availability (busy|free|tentative|unavailable), calendars (array of calendar names; empty = all), end (date-time), start (date-time), hasAlarms (boolean), includeAllDay (boolean, default true), isRecurring (boolean), query (searches event titles and locations), status (none|tentative|confirmed|canceled)
- events_fetch start defaults to now; end defaults to one week from start, or one day if start is date-only; date-only end with omitted start uses end's local midnight; omitted timezone assumes local time
- mcp__iMCP__location_current: "Get the user's current location"; no parameters
- mcp__iMCP__reminders_fetch: "Get reminders from the reminders app with flexible filtering options"; optional params: completed (true=completed, false=incomplete, omitted=all), lists (array of list names; empty = all), query (searches reminder titles), start and end (date-time range)
- reminders_fetch date-only values use local midnight; omitted timezone assumes local time
- All three tool schemas are type object with additionalProperties false and no required fields
- Call succeeded (status ok, 15 ms) as part of cron task a9b330e497a5

## Concepts
- iMCP tool schemas
- tool_describe introspection
- calendar event query
- reminders query
- current location lookup
- date-time filter parameters

_Importance: 3 · Confidence: 1_
