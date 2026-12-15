---
type: discovery
title: Discover MCP Tool Definitions
description: Inspecting calendar and reminder fetch tools
resource: agentmemory://observation/obs_mxj45j7d_b4fd9e8dc92e
tags: ["MCP tools", "calendar event filtering", "reminder management", "parameter schema discovery", "discovery"]
timestamp: 2026-12-11T15:01:01.177845+00:00
source: agentmemory
session_id: local-cf0edae06f3b230e095ba3da4079b9446508226d53fe3b2f22cf23b4cb94998a
importance: 3
confidence: 1
---
# Summary

The agent queried the available tool definitions to understand how to interact with the calendar and reminders systems. This provides the necessary schema for fetching events and reminders with specific filters.

## Facts
- mcp__iMCP__events_fetch allows filtering by availability (busy, free, tentative, unavailable), calendars, date range (start/end), hasAlarms, includeAllDay, isRecurring, query, and status.
- mcp__iMCP__reminders_fetch allows filtering by completed status, date range (start/end), specific lists, and text query.
- Both tools support date-time strings and default to local time if timezone is omitted.

## Concepts
- MCP tools
- calendar event filtering
- reminder management
- parameter schema discovery

_Importance: 3 · Confidence: 1_
