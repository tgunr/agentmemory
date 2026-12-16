---
type: CommandRun
title: Inspect Apple Calendar SQLite Schema
description: Querying OccurrenceCache schema and row count
resource: agentmemory://observation/obs_mx3eb7xp_1b193c59cfcc
tags: ["SQLite schema", "Database triggers", "OccurrenceCache", "macOS Calendar database", "commandrun"]
timestamp: 2026-11-30T15:01:03.853764+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 4
confidence: 1
---
# Summary

The user executed terminal commands to inspect the schema of the macOS Calendar database. This reveals how event occurrences are cached and managed via triggers and specific indices.

## Facts
- Database location: $HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb
- The OccurrenceCache table contains columns: day, event_id, calendar_id, store_id, occurrence_date, occurrence_start_date, occurrence_end_date, latest_possible_alarm, earliest_possible_alarm, and next_reminder_date.
- The table uses triggers (update_cache_days_after_delete, insert, update) to maintain an OccurrenceCacheDays table.
- There are 17 rows in the Calendar table.

## Concepts
- SQLite schema
- Database triggers
- OccurrenceCache
- macOS Calendar database

## Files
- `$HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`

_Importance: 4 · Confidence: 1_
