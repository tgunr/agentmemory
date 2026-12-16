---
type: discovery
title: Tool definitions discovery
description: Exploring available MCP and Personal Assistant tools
resource: agentmemory://observation/obs_mxotwxyg_046928cb3b3d
tags: ["MCP (Model Context Protocol)", "Personal Assistant Plugin", "State-loop receipts", "Provider evidence", "Tool Schema Discovery", "discovery"]
timestamp: 2026-12-15T15:01:01.288840+00:00
source: agentmemory
session_id: local-55cc9c159cf70960467ff2b550a475911a1d6991f60deafdc79befa45fd652e1
importance: 3
confidence: 1
---
# Summary

The agent performed a tool discovery to understand the capabilities of the available MCP tools and the Personal Assistant (pa) plugin. This reveals the schema for calendar, reminder, and complex personal assistant management operations.

## Facts
- mcp__iMCP__events_fetch allows filtering calendar events by availability, calendars, time range, status, and text query.
- mcp__iMCP__reminders_fetch enables fetching reminders with filters for completion status, lists, and time range.
- pa (Personal Assistant Plugin) manages context, recipes, provider evidence, and replay-safe state-loop receipts.
- The 'pa' tool supports operations like status, capabilities, context, recipes, trip_import, and various action/authorization lifecycle steps.

## Concepts
- MCP (Model Context Protocol)
- Personal Assistant Plugin
- State-loop receipts
- Provider evidence
- Tool Schema Discovery

_Importance: 3 · Confidence: 1_
