---
type: CommandRun
title: Query Apple Calendar SQLite Database
description: Running complex SQL queries against Calendar.sqlitedb
resource: agentmemory://observation/obs_mx671qrr_a6374f619be6
tags: ["SQLite", "Core Data epoch", "macOS Calendar database", "SQL temporal arithmetic", "commandrun"]
timestamp: 2026-12-02T14:01:02.919750+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 5
confidence: 1
---
# Summary

The agent executed a series of SQL queries via terminal to retrieve calendar event summaries and time ranges from the macOS Calendar database. This was likely to fetch upcoming schedule information for a specific time window.

## Facts
- Database location: $HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb
- Query targets OccurrenceCache and CalendarItem tables
- Uses Core Data epoch offset (978307200) for date conversions
- Filters for non-hidden, entity_type=0 events between 2026-12-02 and 2026-12-03
- Max day in OccurrenceCache is 2028-11-27

## Concepts
- SQLite
- Core Data epoch
- macOS Calendar database
- SQL temporal arithmetic

## Files
- `$HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`

_Importance: 5 · Confidence: 1_
