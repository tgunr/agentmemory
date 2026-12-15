---
type: discovery
title: Tool definitions discovery
description: Inspecting capabilities for events, reminders, and session search
resource: agentmemory://observation/obs_mxhopnvh_d8cdaab21c42
tags: ["MCP tools", "FTS5 search", "calendar integration", "session history", "discovery"]
timestamp: 2026-12-10T15:01:00.317509+00:00
source: agentmemory
session_id: local-9e229d58c6c21624fe254843ef0d4db957b739bcc41cac13b3e3b87595614f41
importance: 3
confidence: 1
---
# Summary

The agent inspected the schema for several MCP tools to understand how to query calendar events, reminders, and historical conversation data. This enables cross-referencing user requests with past interactions and personal schedule data.

## Facts
- mcp__iMCP__events_fetch allows filtering calendar events by availability, status, query, and time ranges.
- mcp__iMCP__reminders_fetch enables fetching reminders by completion status, lists, and time ranges.
- session_search provides FTS5-based searching of past Hermes conversations via discovery, scrolling, or reading whole sessions.

## Concepts
- MCP tools
- FTS5 search
- calendar integration
- session history

_Importance: 3 · Confidence: 1_
