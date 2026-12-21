---
type: discovery
title: NextCloud MCP tool schemas: calendar events and tasks
description: Described three NextCloud tools for listing calendar events, task calendars, and tasks
resource: agentmemory://observation/obs_mwm6vdxf_9ffc4b22e964
tags: ["NextCloud MCP tools", "calendar events listing", "VTODO task calendars", "task filtering and pagination", "ISO date range queries", "discovery"]
timestamp: 2026-11-18T14:00:42.815396+00:00
source: agentmemory
session_id: local-2dbd20e488e1f1ec5cba96760baedb13d5885c0c993742d8203231e1b981a668
importance: 2
confidence: 1
---
# Summary

Discovered the parameter schemas for the NextCloud MCP calendar and tasks tools. tasks_list_tasks requires a calendar path obtained from tasks_list_calendars, and supports filtering by category, parent task, completion state, and pagination.

## Facts
- mcp__NextCloud__calendar_list_events: lists events in a time range (default next 7 days); optional params: calendar (string, 1-1024 chars, calendar path), from (ISO date, 10-40 chars), to (ISO date, 10-40 chars); required: []
- mcp__NextCloud__tasks_list_calendars: lists own and shared calendars supporting tasks (VTODO); no parameters, required: []
- mcp__NextCloud__tasks_list_tasks: lists tasks including undated ones in one visible task calendar; required: calendar (VTODO calendar path from List task calendars)
- tasks_list_tasks optional params: include_completed (boolean, default false), category (exact match ignoring case, not a pattern, 1-255 chars), parent (UID of parent task to list direct subtasks only), limit (integer 1-200, default 50), offset (integer 0-1000000, default 0; use nextOffset to continue)

## Concepts
- NextCloud MCP tools
- calendar events listing
- VTODO task calendars
- task filtering and pagination
- ISO date range queries

_Importance: 2 · Confidence: 1_
