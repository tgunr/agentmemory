---
type: discovery
title: Discover NextCloud tasks_list_tasks tool
description: Inspection of MCP NextCloud tool definitions
resource: agentmemory://observation/obs_mvzdzgf7_929c21534d97
tags: ["VTODO calendar", "task management", "NextCloud MCP", "pagination", "discovery"]
timestamp: 2026-11-02T15:01:07.936325+00:00
source: agentmemory
session_id: local-5223db1b6df1614dd4c5beef1e2b688cd97deef204faf073777d96c8b69e7a39
importance: 2
confidence: 1
---
# Summary

The agent inspected the schema for the NextCloud tasks_list_tasks tool. This tool is used to retrieve tasks from specific calendars with optional filtering by category, parent task, or completion status.

## Facts
- Tool mcp__NextCloud__tasks_list_tasks allows listing tasks from a VTODO calendar.
- Supports filtering by category (case-insensitive exact match).
- Supports retrieving subtasks by parent UID.
- Supports pagination via limit and offset parameters.
- Optional parameter include_completed defaults to false.

## Concepts
- VTODO calendar
- task management
- NextCloud MCP
- pagination

_Importance: 2 · Confidence: 1_
