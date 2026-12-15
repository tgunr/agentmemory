---
type: discovery
title: Discover NextCloud Calendar MCP Tools
description: Inspecting available calendar management capabilities
resource: agentmemory://observation/obs_mwmyq39g_33248f38b11d
tags: ["MCP", "NextCloud", "calendar API", "ISO date strings", "discovery"]
timestamp: 2026-11-19T03:00:24.959771+00:00
source: agentmemory
session_id: local-96edaf8558ee6de018cc7915559a03ca2c427d4ff01f101a7aa8b8fe5a563961
importance: 3
confidence: 1
---
# Summary

The agent inspected the NextCloud MCP tool definitions to understand how to interact with calendars. This provides the necessary schema for listing calendars and querying specific event time ranges.

## Facts
- mcp__NextCloud__calendar_list_events allows listing events within an ISO date range.
- mcp__NextCloud__calendar_list_events accepts an optional 'calendar' path.
- mcp__NextCloud__calendar_list_calendars retrieves a list of user-visible calendars.

## Concepts
- MCP
- NextCloud
- calendar API
- ISO date strings

_Importance: 3 · Confidence: 1_
