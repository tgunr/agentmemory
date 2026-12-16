---
type: CommandRun
title: Inspect Apple Calendar SQLite schema
description: Exploring OccurrenceCache and CalendarItem tables in Calendar.sqlitedb
resource: agentmemory://observation/obs_mx671kzd_ebaf94721f43
tags: ["SQLite schema", "database triggers", "calendar database", "occurrence caching", "commandrun"]
timestamp: 2026-12-02T14:00:55.417601+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 5
confidence: 1
---
# Summary

The user executed sqlite3 commands to inspect the schema and data of the macOS Calendar database. This reveals the structure of event occurrences, caching mechanisms, and the relationship between calendar items and their cached dates.

## Facts
- Database location: $HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb
- OccurrenceCache table includes day, event_id, calendar_id, and alarm/reminder timestamps
- OccurrenceCacheDays table tracks counts per calendar_id and day
- CalendarItem table contains core event details like summary, location, and dates
- Triggers exist on OccurrenceCache to maintain OccurrenceCacheDays consistency
- Total CalendarItem count is 1398

## Concepts
- SQLite schema
- database triggers
- calendar database
- occurrence caching

## Files
- `$HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`

_Importance: 5 · Confidence: 1_
