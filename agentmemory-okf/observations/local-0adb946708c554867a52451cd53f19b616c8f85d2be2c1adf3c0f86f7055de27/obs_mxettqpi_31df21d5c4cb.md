---
type: discovery
title: Tool Definitions Discovery
description: Inspecting available MCP and session tools
resource: agentmemory://observation/obs_mxettqpi_31df21d5c4cb
tags: ["MCP tools", "FTS5 search", "calendar event filtering", "reminder management", "session history retrieval", "discovery"]
timestamp: 2026-12-08T15:00:50.166910+00:00
source: agentmemory
session_id: local-0adb946708c554867a52451cd53f19b616c8f85d2be2c1adf3c0f86f7055de27
importance: 3
confidence: 1
---
# Summary

The agent performed a tool description lookup to understand the capabilities of available MCP tools and the session search utility. This information is essential for retrieving calendar events, reminders, and historical conversation context.

## Facts
- mcp__iMCP__events_fetch allows filtering calendar events by availability, calendars, time ranges, recurrence, and status.
- mcp__iMCP__reminders_fetch allows fetching reminders with filters for completion status, lists, and time ranges.
- session_search uses FTS5 to search or read past Hermes conversations via query, session_id, or message scrolling.

## Concepts
- MCP tools
- FTS5 search
- calendar event filtering
- reminder management
- session history retrieval

_Importance: 3 · Confidence: 1_
