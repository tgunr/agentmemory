---
type: discovery
title: MCP Tool Schema Discovery
description: Inspecting available iMCP tools for events and reminders
resource: agentmemory://observation/obs_mwutn1nt_6411e70875aa
tags: ["MCP (Model Context Protocol)", "API discovery", "calendar filtering", "reminder management", "discovery"]
timestamp: 2026-11-24T15:00:14.249414+00:00
source: agentmemory
session_id: local-5155854777fde5f5566f8dff84e9cbd092bf6a4285b937f45ef7603de7c52b1e
importance: 3
confidence: 1
---
# Summary

The agent queried the definitions of the iMCP events and reminders tools. This reveals the schema and available parameters for calendar and reminder retrieval via the Model Context Protocol.

## Facts
- mcp__iMCP__events_fetch allows filtering by availability, calendars, time ranges, alarms, recurrence, query, and status.
- mcp__iMCP__reminders_fetch allows filtering by completion status, time ranges, lists, and query text.
- Both tools support ISO date-time strings and default to local time if timezone is omitted.

## Concepts
- MCP (Model Context Protocol)
- API discovery
- calendar filtering
- reminder management

_Importance: 3 · Confidence: 1_
