---
type: CommandRun
title: tool_describe for Google Calendar EVENTS_LIST and memory_frontier
description: post_tool_call hook output describing two available tools
resource: agentmemory://observation/obs_my34bji8_7e6692cabb83
tags: ["Google Calendar API", "incremental sync", "syncToken", "RFC3339 timestamps", "calendar event synchronization", "commandrun"]
timestamp: 2026-12-25T15:01:05.024108+00:00
source: agentmemory
session_id: local-d6ad46d2c41ebfa71a9ee9c125cb3b098f974a9cdb5f50031a250a8da876b044
importance: 4
confidence: 1
---
# Summary

A tool_describe call inspected two available tools, with the Google Calendar EVENTS_LIST connector output fully visible. The description covers event listing, filtering, pagination, and incremental synchronization via sync tokens, including timezone warnings for RFC3339 timestamps. The call completed successfully in 653ms with no errors.

## Facts
- Tool executed: tool_describe with names ["connectors__googlecalendar__EVENTS_LIST", "mcp__agentmemory__memory_frontier"]
- Status: ok, duration_ms: 653, error_message: null, is_error: false
- Task ID: cron:d83aeb5238b5:eca1cc15070244a789bdd60299dff213
- Tool call ID: call_c7db19627f624c148ce2c518fdf9156e
- EVENTS_LIST lists or incrementally synchronizes events from a calendar, defaulting to primary calendar
- Incremental sync uses syncToken and returns nextSyncToken; expired token (HTTP 410) requires new full sync
- timeMin/timeMax must be RFC3339 with mandatory timezone offset; UTC times may misalign with local calendar dates
- orderBy=startTime automatically sets singleEvents=true
- fields parameter supports partial response selection including nextPageToken and nextSyncToken

## Concepts
- Google Calendar API
- incremental sync
- syncToken
- RFC3339 timestamps
- calendar event synchronization

## Files
- `connectors__googlecalendar__EVENTS_LIST`
- `mcp__agentmemory__memory_frontier`

_Importance: 4 · Confidence: 1_
