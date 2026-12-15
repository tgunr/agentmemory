---
type: discovery
title: Discover NextCloud Calendar Tools
description: Inspecting MCP NextCloud tool definitions
resource: agentmemory://observation/obs_mwk3vdie_092e0ffd2953
tags: ["NextCloud API", "MCP tools", "calendar management", "ISO date formatting", "discovery"]
timestamp: 2026-11-17T03:01:11.075430+00:00
source: agentmemory
session_id: local-c1d562e85c2a27fcebef1ae25ea109478fc466e0204241a9b8a249d539f6b068
importance: 3
confidence: 1
---
# Summary

The agent queried the descriptions for NextCloud calendar management tools. This enables interaction with user calendars and event retrieval via the MCP interface.

## Facts
- mcp__NextCloud__calendar_list_calendars: Lists all calendars visible to the user with no required parameters.
- mcp__NextCloud__calendar_list_events: Lists events within a time range.
- mcp__NextCloud__calendar_list_events parameters: optional 'calendar' (path), 'from' (start ISO date), and 'to' (end ISO date).

## Concepts
- NextCloud API
- MCP tools
- calendar management
- ISO date formatting

_Importance: 3 · Confidence: 1_
