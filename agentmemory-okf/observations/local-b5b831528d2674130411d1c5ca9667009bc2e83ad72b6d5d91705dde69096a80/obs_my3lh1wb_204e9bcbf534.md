---
type: CommandRun
title: tool_search discovered calendar and email connectors
description: Searched for calendar events, weather forecast, and google workspace calendar tools
resource: agentmemory://observation/obs_my3lh1wb_204e9bcbf534
tags: ["Google Calendar connector", "tool_search", "SendGrid email statistics", "commandrun"]
timestamp: 2026-12-25T23:01:15.611529+00:00
source: agentmemory
session_id: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80
importance: 4
confidence: 1
---
# Summary

A tool_search was executed to locate relevant connectors for calendar and email operations. It returned 88 available tools, prominently including Google Calendar connectors for listing events across calendars (requiring time_min/time_max), getting current date/time, and managing calendar resources, plus SendGrid connectors for email statistics and IP warmup status. This matters because GET_CURRENT_DATE_TIME should be called first before computing relative dates like "tomorrow" to prevent timezone errors.

## Facts
- Tool: tool_search, status: ok, duration: 2849ms, task_id: cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602
- Queries: "calendar events tomorrow", "weather forecast", "google workspace calendar"
- Total available tools: 88 across googlecalendar and sendgrid connectors
- connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS found; requires time_min and time_max; lists/deduplicates events up to 400 days, max 50 calendars, 2500 events
- connectors__googlecalendar__GET_CURRENT_DATE_TIME found; recommended before computing relative dates like "tomorrow" to avoid timezone off-by-one errors
- connectors__googlecalendar__LIST_CALENDAR_RESOURCES, GET_CALENDAR, DUPLICATE_CALENDAR found for Google Workspace calendar
- connectors__sendgrid__RETRIEVE_STATS_BY_A_SPECIFIC_CLIENT_TYPE and GET_IP_WARMUP_STATUS found; require client_type/start_date and ip_address respectively

## Concepts
- Google Calendar connector
- tool_search
- SendGrid email statistics

## Files
- `tool_search`

_Importance: 4 · Confidence: 1_
