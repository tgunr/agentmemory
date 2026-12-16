---
type: discovery
title: Discover NextCloud MCP Tools
description: Inspecting task and calendar capabilities
resource: agentmemory://observation/obs_mw3oapdg_5b549153f450
tags: ["NextCloud API", "MCP tools", "task management", "calendar integration", "discovery"]
timestamp: 2026-11-05T15:00:53.617032+00:00
source: agentmemory
session_id: local-3ddae23f074b5e92b4650227a5bedc0a43738306f5a048edbc19443e7443104e
importance: 3
confidence: 1
---
# Summary

The system inspected the available tool definitions for the NextCloud MCP server. This reveals the capability to interact with task lists and calendar schedules, which is essential for managing personal productivity data via the API.

## Facts
- mcp__NextCloud__tasks_list_tasks allows listing tasks by calendar, category, or parent UID.
- mcp__NextCloud__tasks_list_tasks supports filtering for completed tasks and pagination via limit/offset.
- mcp__NextCloud__calendar_list_calendars retrieves all calendars visible to the user.

## Concepts
- NextCloud API
- MCP tools
- task management
- calendar integration

_Importance: 3 · Confidence: 1_
