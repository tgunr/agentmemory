---
type: Error
title: Google Calendar connection expired during events list query
description: connectors__googlecalendar__EVENTS_LIST returned CONNECTION_EXPIRED error
resource: agentmemory://observation/obs_my34bopm_e1b0170f70c9
tags: ["connectors__googlecalendar__EVENTS_LIST", "Google Calendar API connection expired", "OAuth reconnection", "連接失效", "error"]
timestamp: 2026-12-25T15:01:11.770524+00:00
source: agentmemory
session_id: local-d6ad46d2c41ebfa71a9ee9c125cb3b098f974a9cdb5f50031a250a8da876b044
importance: 5
confidence: 1
---
# Summary

The Google Calendar events list tool call failed because the app's connection to Google Calendar expired. The error instructs the user to open the provided connect URL to reconnect the app, then retry the call. This is an OAuth/connector session issue rather than a code defect.

## Facts
- Tool: connectors__googlecalendar__EVENTS_LIST
- Error code: CONNECTION_EXPIRED, message: "Reconnect this app to continue."
- Connector: googlecalendar, family: product, connection_id: ca_NUV0tJKC3OLB
- Connect URL: https://portal.nousresearch.com/connect/SB_bdZfTS7Da65FakJvBp_hH
- Task ID: cron:d83aeb5238b5:eca1cc15070244a789bdd60299dff213
- Duration: 1950 ms, status: error, is_error: true
- Query window: 2026-12-25T00:00:00-06:00 to 2026-12-26T00:00:00-06:00, timezone America/Chicago

## Concepts
- connectors__googlecalendar__EVENTS_LIST
- Google Calendar API connection expired
- OAuth reconnection
- 連接失效

## Files
- `tool_call_output`

_Importance: 5 · Confidence: 1_
