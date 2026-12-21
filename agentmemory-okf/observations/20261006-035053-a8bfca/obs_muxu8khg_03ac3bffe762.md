---
type: CommandRun
title: SQLite query fails due to missing updated_at column
description: Worker profile state database sessions table inspection
resource: agentmemory://observation/obs_muxu8khg_03ac3bffe762
tags: ["SQLite schema mismatch", "database column inspection", "Hermes worker profile state", "commandrun"]
timestamp: 2026-10-07T08:20:52.275700+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to query session data from the Hermes worker profile SQLite database, referencing an updated_at column that does not exist in the sessions table. Both queries failed with parse errors and exit code 1, preventing inspection of recent session titles and timestamps.

## Facts
- Database path: ~/.hermes/profiles/worker/state.db
- Queried table: sessions
- Referenced column: updated_at does not exist
- Error message: "no such column: updated_at"
- Exit code: 1
- Both the specific session ID query and the recent sessions ORDER BY query failed

## Concepts
- SQLite schema mismatch
- database column inspection
- Hermes worker profile state

## Files
- `~/.hermes/profiles/worker/state.db`

_Importance: 4 · Confidence: 1_
