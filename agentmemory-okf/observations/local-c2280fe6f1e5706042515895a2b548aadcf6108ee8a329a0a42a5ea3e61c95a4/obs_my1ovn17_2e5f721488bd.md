---
type: Error
title: Google Calendar connection expired during events fetch
description: Cron task failed while listing events across all calendars
resource: agentmemory://observation/obs_my1ovn17_2e5f721488bd
tags: ["Google Calendar connector", "OAuth reconnection", "CONNECTION_EXPIRED", "error"]
timestamp: 2026-12-24T15:01:02.683367+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 4
confidence: 1
---
# Summary

A scheduled Google Calendar event fetch failed because the connector connection expired. The tool returned a reconnect URL and instructed that the user open it before retrying.

## Facts
- Tool called: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- Requested range: 2026-12-24T00:00:00-06:00 to 2026-12-25T00:00:00-06:00
- Error code: CONNECTION_EXPIRED
- Connector: googlecalendar
- Connection ID: ca_BqTlPywogx9p
- Reconnect URL provided for user action
- Hint: ask the user to open the link, then retry the call
- Call duration: 3023 ms

## Concepts
- Google Calendar connector
- OAuth reconnection
- CONNECTION_EXPIRED

_Importance: 4 · Confidence: 1_
