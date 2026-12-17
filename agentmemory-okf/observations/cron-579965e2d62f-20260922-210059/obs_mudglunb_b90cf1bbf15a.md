---
type: CommandRun
title: Attempt to locate iCal SQLite cache
description: Checking directory contents for calendar data
resource: agentmemory://observation/obs_mudglunb_b90cf1bbf15a
tags: ["iCal cache", "macOS container directory", "SQLite cache", "commandrun"]
timestamp: 2026-09-23T02:03:53.826277+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 2
confidence: 0.9
---
# Summary

The user attempted to probe the iCal container directory to find SQLite cache files for calendar data. The command executed successfully but yielded no visible directory content in the output, suggesting the directory might be empty or permissions prevented listing.

## Facts
- Attempted to list contents of /Users/davec/Library/Containers/com.apple.iCal/Data/Library/Calendars/
- The command returned an empty string for the cache content despite a successful exit code

## Concepts
- iCal cache
- macOS container directory
- SQLite cache

## Files
- `/Users/davec/Library/Containers/com.apple.iCal/Data/Library/Calendars/`

_Importance: 2 · Confidence: 0.9_
