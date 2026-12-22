---
type: discovery
title: Calendar and reminder MCP tool schemas
description: Tool metadata for calendar and reminder MCP tools
resource: agentmemory://observation/obs_mxxeiz0h_88d05ed6c8c4
tags: ["MCP tool schema", "calendar event filtering", "reminder list filtering", "date-time range filtering", "discovery"]
timestamp: 2026-12-21T15:00:10.817172+00:00
source: agentmemory
session_id: local-700fdf1c94922978f87b244da672666a1d012497ee45233aebd87271e1033741
importance: 2
confidence: 0.9
---
# Summary

The agent retrieved schema metadata for calendar and reminder MCP tools rather than event or reminder data. This defines how to filter by availability, status, date ranges, calendars, lists, and text queries for future calls.

## Facts
- mcp__iMCP__events_fetch returns calendar events with optional filters: availability enum busy/free/tentative/unavailable; calendars array of calendar names where empty means all calendars; start defaults to now and end defaults to one week from start or one day if start is date-only; if end is date-only and start is omitted it uses end's local midnight; timezone omitted means local time; includeAllDay defaults to true; hasAlarms and isRecurring are booleans; query searches event titles and locations; status enum none/tentative/confirmed/canceled; additionalProperties false and no required properties.
- mcp__iMCP__reminders_fetch returns reminders with optional filters: completed true for completed reminders, false for incomplete, omitted for all; start and end define a date-time range with date-only using local midnight and timezone omitted meaning local time; lists array of reminder list names where empty means all lists; query searches reminder titles; additionalProperties false and no required properties.

## Concepts
- MCP tool schema
- calendar event filtering
- reminder list filtering
- date-time range filtering

_Importance: 2 · Confidence: 0.9_
