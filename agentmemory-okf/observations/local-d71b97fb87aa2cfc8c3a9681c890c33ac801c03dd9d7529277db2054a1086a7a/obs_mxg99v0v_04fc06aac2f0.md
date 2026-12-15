---
type: discovery
title: Tool definitions for calendar, reminders, and session search
description: Inspecting MCP and session tools via tool_describe
resource: agentmemory://observation/obs_mxg99v0v_04fc06aac2f0
tags: ["MCP (Model Context Protocol)", "FTS5 full-text search", "Calendar API", "Reminders API", "Session management", "discovery"]
timestamp: 2026-12-09T15:01:02.671148+00:00
source: agentmemory
session_id: local-d71b97fb87aa2cfc8c3a9681c890c33ac801c03dd9d7529277db2054a1086a7a
importance: 3
confidence: 1
---
# Summary

The agent retrieved metadata and parameter schemas for calendar, reminder, and conversation history tools. This allows for precise querying of user schedules, tasks, and past interactions.

## Facts
- mcp__iMCP__events_fetch: Fetches calendar events with filters for availability, calendars, time range, and status.
- mcp__iMCP__reminders_fetch: Fetches reminders with filters for completion status, lists, and time range.
- session_search: FTS5-based search for past Hermes conversations; supports discovery (query), scrolling (session_id + message_id), and reading (session_id).

## Concepts
- MCP (Model Context Protocol)
- FTS5 full-text search
- Calendar API
- Reminders API
- Session management

## Files
- `mcp__iMCP__events_fetch`
- `mcp__iMCP__reminders_fetch`
- `session_search`

_Importance: 3 · Confidence: 1_
