---
type: discovery
title: Tool Definitions Retrieval
description: Inspecting available MCP and session tools
resource: agentmemory://observation/obs_mwnofzyh_ecf6487e2da1
tags: ["MCP tools", "FTS5 search", "VTODO calendar", "calendar filtering", "task management", "discovery"]
timestamp: 2026-11-19T15:00:24.132924+00:00
source: agentmemory
session_id: local-ab24cc4079bb679e6b47196d8407a6a560c2b02b499d20d3f66ded0546cc17da
importance: 2
confidence: 1
---
# Summary

The agent requested descriptions for three specific tools: an event fetcher, a NextCloud task lister, and a session search utility. This provides the necessary schema to interact with calendar events, task management, and conversation history.

## Facts
- mcp__iMCP__events_fetch: Fetches calendar events with filters for availability, calendars, time range, and status.
- mcp__NextCloud__tasks_list_tasks: Lists tasks from a VTODO calendar with support for categories, subtasks, and pagination.
- session_search: Uses FTS5 to search or read past Hermes conversations; supports discovery, scrolling, and full session reading.

## Concepts
- MCP tools
- FTS5 search
- VTODO calendar
- calendar filtering
- task management

_Importance: 2 · Confidence: 1_
