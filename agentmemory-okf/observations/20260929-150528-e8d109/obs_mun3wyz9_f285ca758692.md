---
type: CommandRun
title: SQLite query fails due to missing created_at column
description: sqlite3 against /Users/davec/.hermes/state.db
resource: agentmemory://observation/obs_mun3wyz9_f285ca758692
tags: ["SQLite", "database schema", "column mismatch", "commandrun"]
timestamp: 2026-09-29T20:06:19.405062+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A sqlite3 command attempted to fetch the 20 most recent sessions ordered by rowid from the Hermes state database, but failed because the sessions table lacks a created_at column. This indicates a schema mismatch or that timestamp data is stored under a different column name.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Table queried: sessions
- Columns requested: rowid, created_at, title, profile
- Error: no such column: created_at
- Exit code: 1

## Concepts
- SQLite
- database schema
- column mismatch

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
