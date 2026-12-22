---
type: Error
title: Google Calendar event lookup failed: app connection required
description: Cron task attempted to list events for 2026-12-21 in America/Chicago and received CONNECTION_REQUIRED.
resource: agentmemory://observation/obs_mxxeksmd_51bfb794b57f
tags: ["Google Calendar events list", "connector authentication", "cron task", "error"]
timestamp: 2026-12-21T15:01:35.845745+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 3
confidence: 1
---
# Summary

A cron job attempted to retrieve Google Calendar events for December 21, 2026 in America/Chicago, but the googlecalendar connector was not connected. The call failed with CONNECTION_REQUIRED and reported zero successful results. The user needs to complete the connector connection and then the calendar query should be retried.

## Facts
- The cron task d83aeb5238b5:db8afdbc8afe4c9e96795ca6bd3a2347 called connectors__googlecalendar__EVENTS_LIST and received an error.
- The request queried events from 2026-12-21T00:00:00-06:00 to 2026-12-22T00:00:00-06:00 with timeZone America/Chicago, orderBy startTime, and fields items(summary,start,end,status),nextPageToken.
- The connector returned error code CONNECTION_REQUIRED with message "Connect this app to continue." and success_count 0, error_count 1, total_count 1.
- The error hint asks the user to open the connector connect URL and retry the call; a connect URL was provided for user action.
- The tool_call_id was call_aa88850958ca.

## Concepts
- Google Calendar events list
- connector authentication
- cron task

_Importance: 3 · Confidence: 1_
