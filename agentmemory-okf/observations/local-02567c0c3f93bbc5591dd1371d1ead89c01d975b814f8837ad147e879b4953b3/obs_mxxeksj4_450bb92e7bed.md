---
type: Error
title: Google Calendar events list failed: connection required
description: Scheduled cron task attempted to fetch 2026-12-21 events but the googlecalendar connector was not connected.
resource: agentmemory://observation/obs_mxxeksj4_450bb92e7bed
tags: ["Google Calendar API", "connector authentication", "cron task", "CONNECTION_REQUIRED error", "EVENTS_LIST", "error"]
timestamp: 2026-12-21T15:01:35.728093+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 3
confidence: 1
---
# Summary

A scheduled cron task tried to list Google Calendar events for the day of 2026-12-21 in America/Chicago, but the calendar connector was not authenticated, so the API call failed and no event data was returned. The next step is to have the user complete the connector connection and retry the event fetch.

## Facts
- Tool called: connectors__googlecalendar__EVENTS_LIST with tool_call_id call_aa88850958ca#0.
- Request parameters: timeMin 2026-12-21T00:00:00-06:00, timeMax 2026-12-22T00:00:00-06:00, timeZone America/Chicago, orderBy startTime, fields items(summary,start,end,status) and nextPageToken.
- Error code: CONNECTION_REQUIRED with message "Connect this app to continue."
- Connector: googlecalendar; connection_id ca_HpJl3zjfVUYk; a connect URL was provided in the portal.
- Hint returned: ask the user to open the connect link, then retry the call.
- Task context: cron:d83aeb5238b5:db8afdbc8afe4c9e96795ca6bd3a2347; duration 3883 ms; status error.

## Concepts
- Google Calendar API
- connector authentication
- cron task
- CONNECTION_REQUIRED error
- EVENTS_LIST

_Importance: 3 · Confidence: 1_
