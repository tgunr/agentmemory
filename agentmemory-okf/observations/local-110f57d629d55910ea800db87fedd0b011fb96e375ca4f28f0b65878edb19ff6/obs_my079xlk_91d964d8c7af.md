---
type: Error
title: Google Calendar connector connection expired
description: Post-tool-call hook: EVENTS_LIST_ALL_CALENDARS failed with CONNECTION_EXPIRED
resource: agentmemory://observation/obs_my079xlk_91d964d8c7af
tags: ["Google Calendar connector", "OAuth connection expiry", "connector reconnection", "error"]
timestamp: 2026-12-23T14:00:30.296897+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 5
confidence: 1
---
# Summary

A scheduled cron task called the Google Calendar events list tool but received a CONNECTION_EXPIRED error. The connector session is no longer valid, so the user must reconnect the app via the portal link before the call can succeed again.

## Facts
- Error code: CONNECTION_EXPIRED; message: "Reconnect this app to continue."
- Connector: googlecalendar
- Failed tool: connectors__googlecalendar__EVENTS_LIST_ALL_CALENDARS
- Requested time range: 2026-12-23T00:00:00-06:00 to 2026-12-24T00:00:00-06:00
- Duration: 2372 ms; task_id: cron:a9b330e497a5:1983e55f90c544d9ae73f27f545c541f
- User must open the provided connect URL and reconnect before retrying

## Concepts
- Google Calendar connector
- OAuth connection expiry
- connector reconnection

_Importance: 5 · Confidence: 1_
