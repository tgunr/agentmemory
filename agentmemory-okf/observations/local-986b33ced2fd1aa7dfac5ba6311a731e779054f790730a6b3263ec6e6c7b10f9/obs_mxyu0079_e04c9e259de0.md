---
type: Error
title: Google Calendar connector requires authentication
description: Cron task attempted to list today's calendar events
resource: agentmemory://observation/obs_mxyu0079_e04c9e259de0
tags: ["Google Calendar connector", "OAuth connection required", "cron scheduled task", "error"]
timestamp: 2026-12-22T15:01:05.925624+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 4
confidence: 1
---
# Summary

A scheduled cron task tried to fetch today's Google Calendar events but the Google Calendar connector is not authenticated. The user must open the provided connect URL to authorize access before the call can be retried.

## Facts
- Tool connectors__googlecalendar__EVENTS_LIST failed with CONNECTION_REQUIRED
- Requested events for 2026-12-22 in America/Chicago timezone (timeMin 2026-12-22T00:00:00-06:00, timeMax 2026-12-23T00:00:00-06:00)
- Requested fields: items(summary,start,end,status),nextPageToken; orderBy startTime
- Connection ID: ca_N0e-4TK7V7Xf; connect URL: https://portal.nousresearch.com/connect/Zr-9CD-mHMYC7snHsYcOWWqG
- Hint: ask user to open connect link, then retry
- Triggered by cron task d83aeb5238b5

## Concepts
- Google Calendar connector
- OAuth connection required
- cron scheduled task

_Importance: 4 · Confidence: 1_
