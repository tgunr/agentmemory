---
type: CommandRun
title: SQLite diagnostic query failed on missing created_at column
description: Python script queried multiple ~/.hermes state.db files; all errored on messages.created_at
resource: agentmemory://observation/obs_mxz1wf2r_8c7f16a19099
tags: ["SQLite schema inspection", "Python sqlite3", "state.db column mismatch", "commandrun"]
timestamp: 2026-12-22T18:42:15.507865+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script attempted to count messages and find the latest created_at timestamp across four Hermes state SQLite databases. Every database errored with "no such column: created_at", indicating the messages table schema lacks that column or uses a different name. The command completed successfully at the shell level despite the query failures.

## Facts
- Ran python3 sqlite3 script in ~/.hermes against state.db, profiles/default/state.db, profiles/systems/state.db, profiles/ctc/state.db
- All four databases returned "no such column: created_at" when selecting max(created_at) from messages
- Script exited with code 0 and is_error false despite per-database query errors
- tool_attempts table inspection was not reached because the script errored before that section
- Command was flagged for heredoc script execution and auto-approved via a saved "always" approval
- Duration: 1127 ms; task_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- SQLite schema inspection
- Python sqlite3
- state.db column mismatch

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/default/state.db`
- `~/.hermes/profiles/systems/state.db`
- `~/.hermes/profiles/ctc/state.db`

_Importance: 4 · Confidence: 1_
