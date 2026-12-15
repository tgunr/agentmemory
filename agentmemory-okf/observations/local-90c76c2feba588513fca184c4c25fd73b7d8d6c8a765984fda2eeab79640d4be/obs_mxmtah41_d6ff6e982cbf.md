---
type: discovery
title: MCP Tool Definitions Discovered
description: Schema exploration for iMCP calendar and reminder tools
resource: agentmemory://observation/obs_mxmtah41_d6ff6e982cbf
tags: ["MCP tools", "calendar API", "reminder management", "tool schema discovery", "discovery"]
timestamp: 2026-12-14T05:08:00.673933+00:00
source: agentmemory
session_id: local-90c76c2feba588513fca184c4c25fd73b7d8d6c8a765984fda2eeab79640d4be
importance: 3
confidence: 1
---
# Summary

The agent inspected the tool schemas for the iMCP integration. This provides the necessary parameter structures for interacting with calendars, event fetching, and reminder management.

## Facts
- mcp__iMCP__events_fetch: Retrieves calendar events with filters for availability, calendars, time range (start/end), alarms, recurring status, query text, and event status.
- mcp__iMCP__calendars_list: Lists all available calendars without required parameters.
- mcp__iMCP__reminders_fetch: Retrieves reminders with filters for completion status, time range, specific lists, and search queries.

## Concepts
- MCP tools
- calendar API
- reminder management
- tool schema discovery

_Importance: 3 · Confidence: 1_
