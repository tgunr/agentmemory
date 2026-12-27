---
type: Observation
title: Tool describe for MCP calendar and location tools
description: Post-tool-call hook for tool_describe invocation
resource: agentmemory://observation/obs_mxyrttxq_89b1495ffd3e
tags: ["MCP tool schema discovery", "calendar event filtering", "iMCP", "observation"]
timestamp: 2026-12-22T14:00:18.638689+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 2
confidence: 1
---
# Summary

The post_tool_call hook recorded a successful tool_describe invocation that returned schemas for two iMCP tools: a calendar events fetcher with flexible filtering options and a current location getter with no parameters. The call completed in 7ms with no errors.

## Facts
- tool_describe returned schemas for mcp__iMCP__events_fetch and mcp__iMCP__location_current
- events_fetch supports filtering by availability, status, calendars, start/end date-time, query text, alarms, recurring, and all-day events
- location_current takes no parameters and returns the user's current location
- Call duration was 7ms with status ok and no error

## Concepts
- MCP tool schema discovery
- calendar event filtering
- iMCP

_Importance: 2 · Confidence: 1_
