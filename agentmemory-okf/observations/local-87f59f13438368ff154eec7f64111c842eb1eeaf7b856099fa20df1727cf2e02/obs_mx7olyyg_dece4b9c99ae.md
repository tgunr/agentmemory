---
type: discovery
title: Tool definitions for events, reminders, and session search
description: Inspecting capabilities of MCP and Hermes tools
resource: agentmemory://observation/obs_mx7olyyg_dece4b9c99ae
tags: ["MCP tools", "FTS5", "calendar filtering", "conversation history search", "discovery"]
timestamp: 2026-12-03T15:00:26.296170+00:00
source: agentmemory
session_id: local-87f59f13438368ff154eec7f64111c842eb1eeaf7b856099fa20df1727cf2e02
importance: 3
confidence: 1
---
# Summary

The agent retrieved the schema definitions for three specific tools. These tools allow for calendar event retrieval, reminder management, and searching through conversation history via FTS5.

## Facts
- mcp__iMCP__events_fetch: Fetches calendar events with filters for availability, calendars, time range, query, and status.
- mcp__iMCP__reminders_fetch: Fetches reminders with filters for completion status, lists, time range, and text query.
- session_search: FTS5-based search for past Hermes conversations; supports discovery, scrolling, and full session reading.

## Concepts
- MCP tools
- FTS5
- calendar filtering
- conversation history search

_Importance: 3 · Confidence: 1_
