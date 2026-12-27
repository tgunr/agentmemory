---
type: discovery
title: iMCP calendar and location tool schemas introspected
description: tool_describe call for three iMCP tools
resource: agentmemory://observation/obs_my3lgbgs_1529529cf591
tags: ["tool introspection", "MCP tool schema", "calendar API", "iMCP", "discovery"]
timestamp: 2026-12-25T23:00:41.356824+00:00
source: agentmemory
session_id: local-eb6c1ca4aea9555a7b88e422da317594bc5fe5dfd885d89ab29d4885d5a634e9
importance: 3
confidence: 1
---
# Summary

A tool_describe call introspected three iMCP tools, revealing their input schemas and descriptions. The events_fetch tool supports flexible calendar event filtering by time range, availability, status, and text query, while calendars_list and location_current take no arguments. This discovery establishes how the agent can access calendar and location data through the MCP interface.

## Facts
- Described mcp__iMCP__calendars_list: lists available calendars, no parameters
- Described mcp__iMCP__events_fetch: fetches calendar events with filters for availability, calendars, start/end date-time, status, query text, hasAlarms, includeAllDay, isRecurring
- Described mcp__iMCP__location_current: gets user's current location, no parameters
- tool_describe completed successfully in 141ms with no errors
- Task ID: cron:579965e2d62f:406f930f7c984e4595a49f5889920491

## Concepts
- tool introspection
- MCP tool schema
- calendar API
- iMCP

_Importance: 3 · Confidence: 1_
