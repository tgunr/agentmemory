---
type: CommandRun
title: Google Calendar events list failed: connection required
description: Tool connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS returned CONNECTION_REQUIRED error
resource: agentmemory://observation/obs_mxv0v7j3_7349c8faadf4
tags: ["Google Calendar API connector authentication", "CONNECTION_REQUIRED error handling", "OAuth app connection flow", "commandrun"]
timestamp: 2026-12-19T23:02:14.751100+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 5
confidence: 1
---
# Summary

A Google Calendar events list call failed because the app is not connected to the googlecalendar connector. The system returned a CONNECTION_REQUIRED error with a connect URL and connection ID, instructing the user to open the link and retry. No calendar data was retrieved.

## Facts
- Tool name: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- Error code: CONNECTION_REQUIRED; message: Connect this app to continue.
- Connector: googlecalendar; family: product; connection_id: ca_u9qxvA0IkfSO
- Connect URL: https://portal.nousresearch.com/connect/X0gJFtBrXpXxxLZpNFZvVltF
- Hint: Ask the user to open the link, then retry the call.
- Requested time range: 2026-12-20T00:00:00-06:00 to 2026-12-21T00:00:00-06:00
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb; duration: 997 ms
- is_error: true; status: error

## Concepts
- Google Calendar API connector authentication
- CONNECTION_REQUIRED error handling
- OAuth app connection flow

_Importance: 5 · Confidence: 1_
