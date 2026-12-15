---
type: discovery
title: Discover Calendar and Reminder MCP Tools
description: Introspection of available MCP tools for event and calendar management
resource: agentmemory://observation/obs_mxom8m5g_1a7d20da3150
tags: ["MCP tools", "calendar management", "event filtering", "Apple Calendar integration", "discovery"]
timestamp: 2026-12-15T11:26:08.932199+00:00
source: agentmemory
session_id: local-13ea29e2819817303425bc413ec1c65257039f02453349faecd65524ae6ad0ba
importance: 3
confidence: 1
---
# Summary

The agent performed a tool discovery operation to understand the capabilities of the integrated MCP servers. This revealed specific tools for fetching calendar events, listing calendars, managing Apple Calendar via specific operations, and fetching reminders.

## Facts
- mcp__iMCP__events_fetch allows filtering by availability, calendars, date range, and status.
- mcp__iMCP__calendars_list provides access to available calendar names.
- mcp__apple_mcp__calendar supports search, open, list, and create operations via Apple Calendar app.
- mcp__iMCP__reminders_fetch is available for interacting with reminders.

## Concepts
- MCP tools
- calendar management
- event filtering
- Apple Calendar integration

_Importance: 3 · Confidence: 1_
