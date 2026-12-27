---
type: CommandRun
title: tool_describe for Google Calendar connector schemas
description: post_tool_call hook result for two calendar tools
resource: agentmemory://observation/obs_my3lh89i_d28cc8fb0022
tags: ["tool schema introspection", "Google Calendar API connector", "connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS", "connectors__googlecalendar__GET_CURRENT_DATE_TIME", "commandrun"]
timestamp: 2026-12-25T23:01:23.862490+00:00
source: agentmemory
session_id: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook returned schema details for two Google Calendar connector tools after a tool_describe call. EVENTS_LIST_ALL_CALENDARS supports bounded event listing across multiple calendars with pagination and filtering, while GET_CURRENT_DATE_TIME provides current time with timezone support for relative date calculations. This metadata enables correct parameter construction for subsequent calendar operations.

## Facts
- Tool name: tool_describe
- Described tools: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS and connectors__googlecalendar__GET_CURRENT_DATE_TIME
- Duration: 1688ms, status: ok, error_message: null
- Task ID: cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602
- EVENTS_LIST_ALL_CALENDARS requires time_min and time_max RFC3339 timestamps; queries max 50 calendars, 20 pages, 2500 events, 400-day range
- EVENTS_LIST_ALL_CALENDARS optional params: q, event_types enum, calendar_ids max 50, show_deleted default false, single_events default true, response_detail minimal/full, max_results_per_calendar 1-2500
- GET_CURRENT_DATE_TIME accepts optional timezone offset parameter defaulting to 0

## Concepts
- tool schema introspection
- Google Calendar API connector
- connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- connectors__googlecalendar__GET_CURRENT_DATE_TIME

_Importance: 5 · Confidence: 1_
