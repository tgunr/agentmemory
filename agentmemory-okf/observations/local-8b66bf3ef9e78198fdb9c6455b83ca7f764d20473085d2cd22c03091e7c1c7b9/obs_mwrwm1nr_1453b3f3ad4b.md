---
type: discovery
title: MCP Tool Definitions: Events and Location
description: Inspecting capabilities of iMCP toolset
resource: agentmemory://observation/obs_mwrwm1nr_1453b3f3ad4b
tags: ["calendar event filtering", "MCP tools", "location services", "iMCP", "discovery"]
timestamp: 2026-11-22T14:00:07.865784+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 3
confidence: 1
---
# Summary

The agent retrieved the schemas for two MCP tools: one for fetching calendar events with advanced filtering and one for retrieving the current location. These tools enable context-aware scheduling and location-based services.

## Facts
- mcp__iMCP__events_fetch allows filtering by availability (busy, free, tentative, unavailable), status (none, tentative, confirmed, canceled), and calendar names.
- mcp__iMCP__events_fetch supports temporal queries via 'start' and 'end' parameters with default behaviors for date-only inputs.
- mcp__iMCP__location_current provides the user's current geographical location.

## Concepts
- calendar event filtering
- MCP tools
- location services
- iMCP

_Importance: 3 · Confidence: 1_
