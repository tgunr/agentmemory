---
type: discovery
title: Tool schema introspection for calendar, reminders, and session search
description: post_tool_call hook output describing three MCP/Hermes tools
resource: agentmemory://observation/obs_my09encn_8f10dab36215
tags: ["tool schema introspection", "calendar event filtering", "reminder filtering", "Hermes conversation search", "FTS5 full-text search", "discovery"]
timestamp: 2026-12-23T15:00:09.527158+00:00
source: agentmemory
session_id: local-549ca28d5045121bb80faeae12578b03fde8ad0851646b5f594e5ddf42691f95
importance: 3
confidence: 1
---
# Summary

The agent introspected three tool schemas via tool_describe: calendar event fetching, reminder fetching, and Hermes session search. This provides the parameter contracts needed to query calendar events, reminders, and past conversation history in subsequent steps.

## Facts
- tool_describe returned schemas for mcp__iMCP__events_fetch, mcp__iMCP__reminders_fetch, and session_search
- events_fetch supports filtering by availability, status, calendars, date range, hasAlarms, includeAllDay, isRecurring, and text query
- reminders_fetch supports filtering by completed status, lists, date range, and text query
- session_search performs FTS5 search over Hermes conversation history with discovery, scroll, lineage, and full-session read shapes
- Call duration was 36ms with status ok and no error

## Concepts
- tool schema introspection
- calendar event filtering
- reminder filtering
- Hermes conversation search
- FTS5 full-text search

_Importance: 3 · Confidence: 1_
