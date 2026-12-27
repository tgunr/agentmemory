---
type: Error
title: Google Calendar connection expired during events query
description: Scheduled calendar sync failed for 2026-12-25 America/Chicago
resource: agentmemory://observation/obs_my34bors_6feada97d93e
tags: ["Google Calendar API", "OAuth connection expired", "calendar connector", "error"]
timestamp: 2026-12-25T15:01:11.848632+00:00
source: agentmemory
session_id: local-d6ad46d2c41ebfa71a9ee9c125cb3b098f974a9cdb5f50031a250a8da876b044
importance: 5
confidence: 1
---
# Summary

A Google Calendar events list call for December 25, 2026 failed because the OAuth connection expired (CONNECTION_EXPIRED). The system returned a re-authentication link and instructed the user to open it and retry. No calendar data was retrieved until the connection is restored.

## Facts
- Tool: connectors__googlecalendar__EVENTS_LIST
- Error code: CONNECTION_EXPIRED, message: "Reconnect this app to continue."
- Connector: googlecalendar, connection_id: ca_NUV0tJKC3OLB
- Query range: 2026-12-25T00:00:00-06:00 to 2026-12-26T00:00:00-06:00, timezone America/Chicago
- Fields requested: items(summary,start,end,status),nextPageToken; orderBy: startTime
- Reconnect URL: https://portal.nousresearch.com/connect/SB_bdZfTS7Da65FakJvBp_hH
- Task ID: cron:d83aeb5238b5:eca1cc15070244a789bdd60299dff213
- Duration: 2046 ms, success_count: 0, error_count: 1

## Concepts
- Google Calendar API
- OAuth connection expired
- calendar connector

_Importance: 5 · Confidence: 1_
