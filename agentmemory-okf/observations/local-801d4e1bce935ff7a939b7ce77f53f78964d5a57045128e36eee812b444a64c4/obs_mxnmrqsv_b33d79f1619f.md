---
type: discovery
title: Discover MCP tools
description: Inspecting available MCP tools via tool_describe
resource: agentmemory://observation/obs_mxnmrqsv_b33d79f1619f
tags: ["MCP", "calendar integration", "location services", "tool discovery", "discovery"]
timestamp: 2026-12-14T18:53:15.247509+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 3
confidence: 1
---
# Summary

The agent queried the tool definitions to understand the capabilities of the available MCP tools. It identified functions for fetching calendar events and determining current location, which will enable context-aware scheduling or location-based tasks.

## Facts
- mcp__iMCP__events_fetch: Fetches calendar events with filters for availability, calendars, time range, alarms, recurrence, query, and status.
- mcp__iMCP__location_current: Retrieves the user's current location.
- events_fetch parameters include availability (busy, free, tentative, unavailable) and status (none, tentative, confirmed, canceled).

## Concepts
- MCP
- calendar integration
- location services
- tool discovery

_Importance: 3 · Confidence: 1_
