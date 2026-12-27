---
type: CommandRun
title: tool_describe inspected three integration connectors
description: post_tool_call hook, task cron:a9b330e497a5:1983e55f90c544d9ae73f27f545c541f
resource: agentmemory://observation/obs_my079rp7_46f9d3b76be0
tags: ["tool schema introspection", "Google Calendar API", "Gmail API", "MCP location service", "connector tools", "commandrun"]
timestamp: 2026-12-23T14:00:22.651679+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 2
confidence: 1
---
# Summary

A post_tool_call observation recorded a successful tool_describe invocation that returned schemas for three connectors: Google Calendar events listing, Gmail email fetching, and MCP current location. The output reveals parameter constraints, rate limits, and error-handling behavior needed to invoke these tools correctly.

## Facts
- tool_describe call completed in 1005 ms with status ok and no error
- Described connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS: lists/deduplicates calendar events, max 400-day range, max 50 calendars, 20 pages, 2500 events; requires time_min/time_max
- Described connectors__gmail__FETCH_EMAILS: lists Gmail messages with query/label filtering and pagination; skips detail fetches returning 404, 429, or 503
- Described mcp__iMCP__location_current (schema truncated in output)
- Calendar tool supports optional q, event_types, calendar_ids, show_deleted, single_events, response_detail, max_results_per_calendar parameters

## Concepts
- tool schema introspection
- Google Calendar API
- Gmail API
- MCP location service
- connector tools

_Importance: 2 · Confidence: 1_
