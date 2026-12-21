---
type: CommandRun
title: SQLite session copy fails: execute() used for multi-row insert
description: Migrating session 20260826_095759_48b148 from ~/.hermes/state.db to ~/.hermes/profiles/ai/state.db
resource: agentmemory://observation/obs_mtaib8gj_ac308e8fcdbc
tags: ["SQLite executemany vs execute bulk insert", "database profile migration", "full-text search rebuild", "commandrun"]
timestamp: 2026-08-26T19:48:36.880848+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A Python script tried to copy session 20260826_095759_48b148 (messages, session row, model usage) from the main Hermes state database into the ai profile database, remapping message IDs above the target max and rebuilding FTS indexes. It failed inserting messages because tc.execute() was given a list of row tuples instead of tc.executemany(); SQLite expected 24 bindings for one row but received 141 values across multiple rows. The transaction was not committed, so no data was copied and the FTS rebuild never ran.

## Facts
- Source DB: ~/.hermes/state.db; target DB: ~/.hermes/profiles/ai/state.db
- Session ID migrated: 20260826_095759_48b148
- Error: sqlite3.ProgrammingError - Incorrect number of bindings supplied; statement uses 24, 141 supplied
- Failure at tc.execute() INSERT INTO messages with new_mrows (a list of row tuples)
- Root cause: execute() accepts one row binding; executemany() is required for multiple rows
- messages table has 24 columns; 141 values corresponds to multiple rows passed to execute()
- Session insert and session_model_usage insert preceded the failure; nothing committed

## Concepts
- SQLite executemany vs execute bulk insert
- database profile migration
- full-text search rebuild

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
