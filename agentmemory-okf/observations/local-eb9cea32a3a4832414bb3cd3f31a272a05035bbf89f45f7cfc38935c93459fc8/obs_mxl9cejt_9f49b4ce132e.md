---
type: discovery
title: Discover MCP Tools
description: Inspecting available reminder and location tools
resource: agentmemory://observation/obs_mxl9cejt_9f49b4ce132e
tags: ["MCP tools", "reminders API", "location services", "filtering parameters", "discovery"]
timestamp: 2026-12-13T03:01:52.169284+00:00
source: agentmemory
session_id: local-eb9cea32a3a4832414bb3cd3f31a272a05035bbf89f45f7cfc38935c93459fc8
importance: 2
confidence: 1
---
# Summary

The agent queried the tool definitions to understand the capabilities of the available MCP tools. This enables the agent to retrieve reminders and location data for subsequent tasks.

## Facts
- mcp__iMCP__reminders_fetch allows filtering by completed status, date ranges (start/end), lists, and text queries.
- mcp__iMCP__location_current provides the user's current location with no required parameters.
- The reminders tool uses ISO 8601 date-time strings and assumes local time if timezone is omitted.

## Concepts
- MCP tools
- reminders API
- location services
- filtering parameters

_Importance: 2 · Confidence: 1_
