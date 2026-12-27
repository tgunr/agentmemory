---
type: discovery
title: Described Google Calendar EVENTS_LIST_ALL_CALENDARS tool schema
description: Routine tool_describe for Google Calendar connector
resource: agentmemory://observation/obs_my1ovgm5_62583f62b92e
tags: ["Google Calendar API", "RFC3339 timestamps", "event listing", "discovery"]
timestamp: 2026-12-24T15:00:54.365610+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 2
confidence: 1
---
# Summary

A tool_describe call retrieved the full parameter schema for the Google Calendar events listing connector. The tool supports cross-calendar event queries with time-bounded ranges, optional text search, event type filtering, and configurable response detail levels. Results are paginated with hard caps on calendars, pages, and items.

## Facts
- Tool connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS lists/deduplicates events across up to 50 calendars for a time range of at most 400 days
- Required parameters: time_min and time_max as RFC3339 timestamps with mandatory timezone offset
- Optional parameters: q (free text search), event_types (birthday/default/focusTime/fromGmail/outOfOffice/workingLocation), calendar_ids (max 50), show_deleted, single_events (default true), response_detail (minimal/full), max_results_per_calendar (1-2500)
- Hard limits: 50 calendars queried, 20 total pages fetched, 2500 event items collected
- response_detail defaults to "minimal" returning compact summary_view; "full" adds detailed events array

## Concepts
- Google Calendar API
- RFC3339 timestamps
- event listing

_Importance: 2 · Confidence: 1_
