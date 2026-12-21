---
type: CommandRun
title: Inspect opencode.db session time columns and imgtagplus sessions
description: SQLite schema inspection of opencode session table
resource: agentmemory://observation/obs_muxu6quq_7ab3ee8c84f0
tags: ["SQLite schema inspection", "opencode session database", "epoch millisecond timestamp conversion", "commandrun"]
timestamp: 2026-10-07T08:19:27.217356+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command against the opencode SQLite database to confirm the session table's timestamp column naming and to locate prior sessions related to "imgtagplus" or tagged titles. The schema confirmed time_created, time_updated, time_compacting, and time_archived columns, but the filtered session lookup returned no results, suggesting no stored sessions match the imgtagplus/tag filter.

## Facts
- Database path: ~/.local/share/opencode/opencode.db
- session table has time columns: time_created (integer NOT NULL), time_updated (integer NOT NULL), time_compacting (integer), time_archived (integer)
- Query filtered sessions by directory LIKE '%imgtagplus%' OR title LIKE '%tag%', ordered by time_updated DESC LIMIT 12
- The imgtagplus sessions query returned zero rows
- SQLite timestamps are epoch milliseconds, converted via datetime(time_updated/1000,'unixepoch','localtime')
- Command exited with code 0 and no errors

## Concepts
- SQLite schema inspection
- opencode session database
- epoch millisecond timestamp conversion

## Files
- `~/.local/share/opencode/opencode.db`

_Importance: 3 · Confidence: 1_
