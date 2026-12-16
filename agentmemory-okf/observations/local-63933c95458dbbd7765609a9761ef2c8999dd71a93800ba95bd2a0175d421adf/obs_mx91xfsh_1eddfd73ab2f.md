---
type: discovery
title: Discover MCP Tools
description: Inspecting available iMCP tool definitions
resource: agentmemory://observation/obs_mx91xfsh_1eddfd73ab2f
tags: ["MCP (Model Context Protocol)", "calendar integration", "location services", "tool discovery", "discovery"]
timestamp: 2026-12-04T14:01:02.513608+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 3
confidence: 1
---
# Summary

The agent queried the tool definitions for the iMCP server to understand the capabilities of the calendar and location tools. This allows for structured parameter usage in subsequent tool calls.

## Facts
- mcp__iMCP__events_fetch: Fetches calendar events with filters for availability, calendars, time range, recurrence, query, and status.
- mcp__iMCP__location_current: Retrieves the user's current location.
- events_fetch supports status enums: none, tentative, confirmed, canceled.
- events_fetch supports availability enums: busy, free, tentative, unavailable.

## Concepts
- MCP (Model Context Protocol)
- calendar integration
- location services
- tool discovery

_Importance: 3 · Confidence: 1_
