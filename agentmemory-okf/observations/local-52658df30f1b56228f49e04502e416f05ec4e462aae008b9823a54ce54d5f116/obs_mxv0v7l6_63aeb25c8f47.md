---
type: Error
title: Google Calendar connector connection required
description: Tool call failed due to missing Google Calendar OAuth connection
resource: agentmemory://observation/obs_mxv0v7l6_63aeb25c8f47
tags: ["Google Calendar API", "OAuth connector connection required", "tool call error handling", "error"]
timestamp: 2026-12-19T23:02:14.826717+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A tool call to list all Google Calendar events failed because the Google Calendar connector is not connected. The system returned a CONNECTION_REQUIRED error with a connect URL and hint instructing the user to open the link and retry. The call requested events between December 20 and December 21, 2026 in Central time.

## Facts
- Tool connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS failed with error code CONNECTION_REQUIRED
- Error message: Connect this app to continue.
- Connection ID: ca_u9qxvA0IkfSO, connector family: product
- Requested time range: 2026-12-20T00:00:00-06:00 to 2026-12-21T00:00:00-06:00
- Connect URL provided: https://portal.nousresearch.com/connect/[REDACTED]
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb; duration 1075ms
- Turn ID: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116:cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb:21c13cd2

## Concepts
- Google Calendar API
- OAuth connector connection required
- tool call error handling

_Importance: 4 · Confidence: 1_
