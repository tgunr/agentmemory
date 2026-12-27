---
type: Error
title: Google Calendar connection expired during event listing
description: Cron task failed to list calendar events for 2026-12-26 to 2026-12-27
resource: agentmemory://observation/obs_my3lhd8h_b24486cc8ecf
tags: ["Google Calendar API", "OAuth connector authentication", "connection expired", "calendar event synchronization", "error"]
timestamp: 2026-12-25T23:01:30.305433+00:00
source: agentmemory
session_id: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80
importance: 5
confidence: 1
---
# Summary

The Google Calendar EVENTS_LIST_ALL_CALENDARS tool returned a CONNECTION_EXPIRED error while attempting to list events for December 26-27, 2026. The user already has a sign-in link from an earlier answer and must finish it before the app can reconnect and retry the call.

## Facts
- Tool: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- Error code: CONNECTION_EXPIRED, connector: googlecalendar
- Connection ID: ca_g03cY0Tu-4BO
- Time range: 2026-12-26T00:00:00-06:00 to 2026-12-27T00:00:00-06:00
- Task ID: cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602
- Duration: 955ms; user has pending sign-in link to complete before retry

## Concepts
- Google Calendar API
- OAuth connector authentication
- connection expired
- calendar event synchronization

_Importance: 5 · Confidence: 1_
