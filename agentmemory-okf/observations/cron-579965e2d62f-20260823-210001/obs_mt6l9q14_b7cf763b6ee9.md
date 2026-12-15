---
type: discovery
title: Discover mcp__iMCP__events_fetch tool
description: Schema inspection of calendar event retrieval tool
resource: agentmemory://observation/obs_mt6l9q14_b7cf763b6ee9
tags: ["calendar API", "event filtering", "MCP tool schema", "discovery"]
timestamp: 2026-08-24T02:00:20.487254+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260823_210001
importance: 3
confidence: 1
---
# Summary

The agent inspected the schema for the calendar event fetch tool. This enables the agent to perform complex queries against calendar data using specific filters for availability, status, and time ranges.

## Facts
- Tool name: mcp__iMCP__events_fetch
- Supports filtering by availability (busy, free, tentative, unavailable)
- Supports filtering by status (none, tentative, confirmed, canceled)
- Parameters include query (text search), calendars (array of names), and date ranges (start/end)
- Default time range is one week from start if end is not provided

## Concepts
- calendar API
- event filtering
- MCP tool schema

_Importance: 3 · Confidence: 1_
