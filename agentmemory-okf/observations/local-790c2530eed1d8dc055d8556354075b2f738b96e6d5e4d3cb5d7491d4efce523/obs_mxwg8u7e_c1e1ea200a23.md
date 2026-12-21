---
type: CommandRun
title: tool_search executed for weather and calendar queries
description: Searched for tools matching "weather forecast tomorrow" and "calendar events list"
resource: agentmemory://observation/obs_mxwg8u7e_c1e1ea200a23
tags: ["tool_search", "calendar events list", "Google Calendar connector", "MCP calendar servers", "commandrun"]
timestamp: 2026-12-20T23:00:31.082881+00:00
source: agentmemory
session_id: local-790c2530eed1d8dc055d8556354075b2f738b96e6d5e4d3cb5d7491d4efce523
importance: 5
confidence: 1
---
# Summary

A tool_search was run to find relevant capabilities for weather and calendar queries. It identified Google Calendar EVENTS_LIST as the strongest match for listing calendar events, along with several partial matches from iMCP and Apple Calendar MCP servers that lack list support. The search also surfaced current date/time and Calendly availability tools relevant to the weather/tomorrow query context.

## Facts
- Tool: tool_search, status: ok, duration: 4626ms, task_id: cron:579965e2d62f:3195e684cfc141f99684cc88384f8c17
- Queries: ["weather forecast tomorrow", "calendar events list"], total_available: 309
- "calendar events list" strong match: connectors__googlecalendar__EVENTS_LIST (tier: strong, missing: [])
- Partial matches for list: mcp__iMCP__events_fetch, mcp__apple_mcp__calendar, mcp__iMCP__events_create (all missing "list")
- Other found tools: connectors__googlecalendar__GET_CURRENT_DATE_TIME, connectors__calendly__LIST_EVENT_TYPE_AVAILABLE_TIMES, connectors__resend_mcp__SEND_BROADCAST

## Concepts
- tool_search
- calendar events list
- Google Calendar connector
- MCP calendar servers

## Files
- `tool_search`

_Importance: 5 · Confidence: 1_
