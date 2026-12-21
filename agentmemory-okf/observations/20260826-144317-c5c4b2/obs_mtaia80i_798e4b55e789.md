---
type: CommandRun
title: Compare session tables between Hermes state DBs
description: execute_code inspected source and target SQLite databases for session_id tables
resource: agentmemory://observation/obs_mtaia80i_798e4b55e789
tags: ["SQLite database schema comparison", "session data migration", "PRAGMA table_info introspection", "commandrun"]
timestamp: 2026-08-26T19:47:49.647474+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A Python script queried both the source and target Hermes SQLite databases to identify tables containing a session_id column and count rows matching session ID 20260826_095759_48b148. Both databases contain the same three session-aware tables (messages, compression_locks, session_model_usage), with messages having 141 rows and session_model_usage having 3 rows to be copied. This appears to be a pre-migration data inventory step before copying session data to the AI profile database.

## Facts
- Script compared ~/.hermes/state.db (source) and ~/.hermes/profiles/ai/state.db (target)
- Session ID SID = 20260826_095759_48b148
- Both DBs share three tables with session_id column: messages, compression_locks, session_model_usage
- messages: 141 rows for SID in source (will copy)
- session_model_usage: 3 rows for SID in source (will copy)
- compression_locks: 0 rows for SID in source
- Exit code 0, duration 11.64s, output 267 bytes

## Concepts
- SQLite database schema comparison
- session data migration
- PRAGMA table_info introspection

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
