---
type: discovery
title: NextCloud calendar_list_events tool schema
description: Inspected MCP tool definition and parameters
resource: agentmemory://observation/obs_mw6h0mex_aea446482256
tags: ["MCP tool schema", "NextCloud calendar", "calendar_list_events", "ISO date range query", "discovery"]
timestamp: 2026-11-07T14:00:24.437612+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 2
confidence: 1
---
# Summary

Described the NextCloud MCP calendar_list_events tool to learn its interface. It accepts optional calendar path plus ISO date bounds and defaults to the next 7 days. This is needed to query calendar events correctly.

## Facts
- Tool name: mcp__NextCloud__calendar_list_events
- Purpose: lists calendar events in a time range; default range is the next 7 days
- Parameters: calendar (optional string, 1-1024 chars, calendar path), from (optional ISO date string, 10-40 chars), to (optional ISO date string, 10-40 chars)
- No required parameters; additionalProperties is false

## Concepts
- MCP tool schema
- NextCloud calendar
- calendar_list_events
- ISO date range query

_Importance: 2 · Confidence: 1_
