---
type: CommandRun
title: Query Apple Calendar SQLite database
description: Executing SQL via terminal to inspect occurrence cache
resource: agentmemory://observation/obs_mx3ebbq3_ab45982552bd
tags: ["SQLite", "macOS Calendar database", "Cocoa epoch conversion", "event occurrence cache", "commandrun"]
timestamp: 2026-11-30T15:01:08.763421+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 5
confidence: 1
---
# Summary

The user executed a read-only SQLite query against the macOS Calendar database to find upcoming events without reminders within a specific window. The query also retrieved the overall date range present in the OccurrenceCache.

## Facts
- Database path: $HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb
- Query selects distinct event start times and summaries from OccurrenceCache joined with CalendarItem
- The SQLite timestamp offset used is 978307200 (Apple Cocoa epoch to Unix epoch conversion)
- Query result for date range check: 2024-12-19 to 2028-11-27

## Concepts
- SQLite
- macOS Calendar database
- Cocoa epoch conversion
- event occurrence cache

## Files
- `$HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`

_Importance: 5 · Confidence: 1_
