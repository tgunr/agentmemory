---
type: discovery
title: Discover NextCloud MCP tools
description: Inspecting calendar and task listing capabilities
resource: agentmemory://observation/obs_mwf3u5gu_940481bb356f
tags: ["NextCloud API", "calendar management", "task management", "ISO date formatting", "pagination", "discovery"]
timestamp: 2026-11-13T15:01:23.111668+00:00
source: agentmemory
session_id: local-f213170afbbc5ff64297bfb655e250c9f92967a6cd65cb2d05a220aede24ed7a
importance: 3
confidence: 1
---
# Summary

The agent inspected the schema for NextCloud calendar and task tools. This information is necessary to perform time-based event retrieval and task management within the NextCloud ecosystem.

## Facts
- mcp__NextCloud__calendar_list_events allows listing events within an ISO date range.
- mcp__NextCloud__tasks_list_tasks allows filtering tasks by category, parent UID, and completion status.
- Task listing supports pagination via limit and offset.

## Concepts
- NextCloud API
- calendar management
- task management
- ISO date formatting
- pagination

_Importance: 3 · Confidence: 1_
