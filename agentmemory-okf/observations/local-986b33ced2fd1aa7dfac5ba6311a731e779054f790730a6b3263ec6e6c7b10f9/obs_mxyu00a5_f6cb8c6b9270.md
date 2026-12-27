---
type: Error
title: Google Calendar connector not connected
description: Scheduled events list call failed with CONNECTION_REQUIRED
resource: agentmemory://observation/obs_mxyu00a5_f6cb8c6b9270
tags: ["Google Calendar connector", "OAuth connection", "CONNECTION_REQUIRED error", "error"]
timestamp: 2026-12-22T15:01:06.029010+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 5
confidence: 1
---
# Summary

A scheduled cron task attempted to list Google Calendar events for December 22, 2026 in the America/Chicago timezone, but the call failed because the Google Calendar app is not connected. The user must open the provided connect URL to authorize access before retrying.

## Facts
- Tool call connectors__googlecalendar__EVENTS_LIST failed with code CONNECTION_REQUIRED
- Connector: googlecalendar, connection_id: ca_N0e-4TK7V7Xf
- Requested events for 2026-12-22 (America/Chicago) with timeMin 2026-12-22T00:00:00-06:00 and timeMax 2026-12-23T00:00:00-06:00
- Connect URL provided: https://portal.nousresearch.com/connect/Zr-9CD-mHMYC7snHsYcOWWqG
- Hint: ask user to open the link, then retry the call
- Duration: 1290 ms; task_id cron:d83aeb5238b5:fedfaee22e62480680419af97fe4bb4c

## Concepts
- Google Calendar connector
- OAuth connection
- CONNECTION_REQUIRED error

_Importance: 5 · Confidence: 1_
