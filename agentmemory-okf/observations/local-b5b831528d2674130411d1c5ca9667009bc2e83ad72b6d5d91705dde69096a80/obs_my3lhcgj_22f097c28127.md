---
type: CommandRun
title: Google Calendar connector connection expired
description: POST tool call hook: GET_CURRENT_DATE_TIME failed with CONNECTION_EXPIRED
resource: agentmemory://observation/obs_my3lhcgj_22f097c28127
tags: ["Google Calendar connector", "OAuth connection expiration", "connector reconnection / re-authentication", "commandrun"]
timestamp: 2026-12-25T23:01:29.299166+00:00
source: agentmemory
session_id: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80
importance: 4
confidence: 1
---
# Summary

A Google Calendar GET_CURRENT_DATE_TIME call for the America/Chicago timezone failed because the Nous Research connector connection (ca_g03cY0Tu-4BO) expired. The error instructs the user to open the portal connect URL to re-authenticate before retrying; the call cannot proceed until reconnection is completed.

## Facts
- Tool: connectors__googlecalendar__GET_CURRENT_DATE_TIME, input: {"timezone": "America/Chicago"}
- Result: is_error=true, status=error, duration_ms=2131
- Error code: CONNECTION_EXPIRED; message: "Reconnect this app to continue."; connector: googlecalendar; family: product
- Connection ID: ca_g03cY0Tu-4BO; hint: ask user to open the connect link, then retry
- Reconnect URL (redacted): https://portal.nousresearch.com/connect/[REDACTED]
- Task ID: cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602; turn ID: local-b5b831528d2674130411d1c5ca9667009bc2e83ad72b6d5d91705dde69096a80:cron:579965e2d62f:9c03cb65a91347dcb8aae98f33802602:a2b5700c

## Concepts
- Google Calendar connector
- OAuth connection expiration
- connector reconnection / re-authentication

_Importance: 4 · Confidence: 1_
