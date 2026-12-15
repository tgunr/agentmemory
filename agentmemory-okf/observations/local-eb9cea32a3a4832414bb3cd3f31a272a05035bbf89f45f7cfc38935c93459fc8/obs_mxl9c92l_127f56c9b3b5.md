---
type: discovery
title: Discover Apple Calendar and iMCP tools
description: Introspection of available calendar-related MCP tools
resource: agentmemory://observation/obs_mxl9c92l_127f56c9b3b5
tags: ["MCP tools", "Calendar API", "event management", "ISO 8601 dates", "discovery"]
timestamp: 2026-12-13T03:01:45.069660+00:00
source: agentmemory
session_id: local-eb9cea32a3a4832414bb3cd3f31a272a05035bbf89f45f7cfc38935c93459fc8
importance: 3
confidence: 1
---
# Summary

The agent used tool_describe to inspect the capabilities of the Apple Calendar and iMCP toolsets. This provides the necessary schema information to interact with calendar events, fetch lists, and manage calendar names.

## Facts
- mcp__apple_mcp__calendar allows searching, opening, listing, and creating events in Apple Calendar.
- mcp__iMCP__events_fetch provides flexible filtering for events by availability, status, and calendar name.
- mcp__iMCP__calendars_list retrieves a list of all available calendars.
- Calendar operations support ISO format dates and specific enums for status and availability.

## Concepts
- MCP tools
- Calendar API
- event management
- ISO 8601 dates

_Importance: 3 · Confidence: 1_
