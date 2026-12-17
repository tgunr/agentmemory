---
type: discovery
title: Discover NextCloud Task List Tool
description: Inspection of mcp__NextCloud__tasks_list_tasks tool schema
resource: agentmemory://observation/obs_mw53qee6_792cc60da7bb
tags: ["VTODO calendar", "NextCloud tasks", "task pagination", "subtask hierarchy", "discovery"]
timestamp: 2026-11-06T15:00:46.298335+00:00
source: agentmemory
session_id: local-3356654689a52a1b76355301f2a69e4e42625559c9dbb6509d5829d74b105e49
importance: 3
confidence: 1
---
# Summary

The agent inspected the schema for the NextCloud tasks list tool. This provides the necessary parameters for querying tasks, filtering by category, and navigating subtask hierarchies.

## Facts
- Tool allows listing tasks from a specific VTODO calendar path.
- Supports filtering by category (case-insensitive exact match).
- Supports retrieving subtasks of a specific task using a UID via the 'parent' parameter.
- Includes pagination via 'limit' (max 200) and 'offset' parameters.
- Optional 'include_completed' flag to toggle visibility of finished tasks.

## Concepts
- VTODO calendar
- NextCloud tasks
- task pagination
- subtask hierarchy

_Importance: 3 · Confidence: 1_
