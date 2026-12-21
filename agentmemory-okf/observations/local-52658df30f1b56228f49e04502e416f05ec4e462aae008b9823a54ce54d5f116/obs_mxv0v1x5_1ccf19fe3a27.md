---
type: discovery
title: Described Google Calendar events list tool schema
description: tool_describe returned parameters for connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
resource: agentmemory://observation/obs_mxv0v1x5_1ccf19fe3a27
tags: ["Google Calendar API", "tool schema discovery", "event listing", "discovery"]
timestamp: 2026-12-19T23:02:07.481868+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 2
confidence: 1
---
# Summary

A tool_describe invocation retrieved the parameter schema for the Google Calendar connector tool that lists and deduplicates events across calendars for a specified time range. The schema shows required time bounds, optional filtering by search terms, event types, calendar IDs, and response detail level, with successful completion in 460 ms.

## Facts
- Tool called: tool_describe targeting connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- Required parameters: time_min (lower bound, inclusive), time_max (upper bound, exclusive); both RFC3339 timestamps
- Optional parameters: q, event_types, calendar_ids, show_deleted (default false), single_events (default true), response_detail (default minimal), max_results_per_calendar
- response_detail values: minimal (summary_view only) or full (summary_view plus full events array)
- Call completed successfully in 460 ms with no error; task_id cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb

## Concepts
- Google Calendar API
- tool schema discovery
- event listing

_Importance: 2 · Confidence: 1_
