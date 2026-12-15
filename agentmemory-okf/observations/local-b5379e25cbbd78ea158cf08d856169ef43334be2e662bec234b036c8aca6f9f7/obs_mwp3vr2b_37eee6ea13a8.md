---
type: discovery
title: Discover MCP Calendar and Reminder Tools
description: Introspection of iMCP tool definitions
resource: agentmemory://observation/obs_mwp3vr2b_37eee6ea13a8
tags: ["calendar integration", "reminder management", "MCP tools", "iMCP", "discovery"]
timestamp: 2026-11-20T15:00:19.514447+00:00
source: agentmemory
session_id: local-b5379e25cbbd78ea158cf08d856169ef43334be2e662bec234b036c8aca6f9f7
importance: 3
confidence: 1
---
# Summary

The agent inspected the available tool definitions for the iMCP server. This reveals the capability to fetch calendar events and reminders with specific filtering criteria.

## Facts
- mcp__iMCP__events_fetch allows filtering events by availability (busy, free, etc.), calendars, status, and time ranges.
- mcp__iMCP__reminders_fetch allows filtering reminders by completion status, specific lists, and time ranges.
- Both tools support text-based queries for titles/locations and optional start/end date-time parameters.

## Concepts
- calendar integration
- reminder management
- MCP tools
- iMCP

_Importance: 3 · Confidence: 1_
