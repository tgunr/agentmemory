---
type: CommandRun
title: Query sessions from Hermes state database
description: execute_code ran sqlite3 query on ~/.hermes/state.db
resource: agentmemory://observation/obs_mvulkh23_455d6caa949c
tags: ["SQLite database query", "session management", "Hermes state database", "commandrun"]
timestamp: 2026-10-30T06:34:34.968657+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Executed a Python snippet via terminal to query the Hermes state SQLite database for the 8 most recently active message sessions. The results list session IDs paired with their maximum row IDs, showing recent activity from October 2026 plus one older session from October 6.

## Facts
- SQL query: SELECT session_id, MAX(rowid) FROM messages GROUP BY session_id ORDER BY MAX(rowid) DESC LIMIT 8
- Database path: ~/.hermes/state.db
- 8 sessions returned, most recent: 20261030_004614_797bda (rowid 226590)
- Exit code: 0, duration: 42.3 seconds, output bytes: 230
- Kernel mode: session, reused: false, execution_count: 1

## Concepts
- SQLite database query
- session management
- Hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
