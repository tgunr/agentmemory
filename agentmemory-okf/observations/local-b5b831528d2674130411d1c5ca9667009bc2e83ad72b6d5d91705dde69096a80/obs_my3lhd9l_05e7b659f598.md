---
type: CommandRun
title: Google Calendar connector calls failed with expired connection
description: POST_TOOL_CALL hook output showing two CONNECTION_EXPIRED errors
resource: agentmemory://observation/obs_my3lhd9l_05e7b659f598
tags: ["Google Calendar connector", "OAuth connection expired", "API authentication", "commandrun"]
timestamp: 2026-12-25T23:01:30.345323+00:00
source: agentmemory
session_id: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80
importance: 5
confidence: 1
---
# Summary

Two scheduled Google Calendar API calls failed because the app's OAuth connection expired. The user must open the provided reconnection link and complete sign-in before calendar operations can be retried.

## Facts
- Two Google Calendar connector calls failed: GET_CURRENT_DATE_TIME (timezone America/Chicago) and EVENTS_LIST_ALL_CALENDARS for 2026-12-26 to 2026-12-27
- Both errors have code CONNECTION_EXPIRED with message "Reconnect this app to continue."
- Connection ID: ca_g03cY0Tu-4BO; reconnection URL: https://portal.nousresearch.com/connect/oFUQTT-5V-kZJZbL-dSzlTk5
- Task ID: cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602; success_count: 0, error_count: 2

## Concepts
- Google Calendar connector
- OAuth connection expired
- API authentication

_Importance: 5 · Confidence: 1_
