---
type: Error
title: Google Calendar connector expired during events list
description: Tool call failed with CONNECTION_EXPIRED for the Dec 24, 2026 date range
resource: agentmemory://observation/obs_my1ovn2o_adc21510a367
tags: ["Google Calendar connector", "OAuth reconnection", "CONNECTION_EXPIRED", "cron scheduled task", "error"]
timestamp: 2026-12-24T15:01:02.736519+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 5
confidence: 1
---
# Summary

A scheduled cron task attempted to list Google Calendar events for December 24, 2026 across all calendars, but the connector session had expired. The tool returned a CONNECTION_EXPIRED error with a reconnect URL; the user needs to reauthorize the Google Calendar app before retrying.

## Facts
- Tool connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS failed with error code CONNECTION_EXPIRED
- Queried time range: 2026-12-24T00:00:00-06:00 to 2026-12-25T00:00:00-06:00
- Connection ID: ca_BqTlPywogx9p
- Reconnect URL: https://portal.nousresearch.com/connect/BhuDzrjEBNGqGRBSv4mfJnJy
- Call duration 3110ms; 0 successes, 1 error
- User must open the reconnect link, then retry the call

## Concepts
- Google Calendar connector
- OAuth reconnection
- CONNECTION_EXPIRED
- cron scheduled task

_Importance: 5 · Confidence: 1_
