---
type: CommandRun
title: Verify target session and cross-reference rows in SQLite
description: Python sqlite3 script checked session metadata and related rows in two Hermes state databases
resource: agentmemory://observation/obs_muqlipco_e8228ba1ca9c
tags: ["SQLite", "FTS5 full-text search", "session migration / merge data integrity", "sqlite3 Python module", "commandrun"]
timestamp: 2026-10-02T06:42:25.366499+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

A Python sqlite3 script was run to validate a target session before what appears to be a merge or migration. It confirmed the session's metadata and message count, verified FTS indexing works (2421 "kanban" hits), and enumerated every table in the source profile DB that holds rows tied to that session. This ensures no orphaned or missed references exist during the operation.

## Facts
- Target session 20261002_011838_908e51 in /Users/davec/.hermes/state.db has title "KanBan example and triage explanation", 60 messages, profile "cc", archived=0, hidden=0
- FTS5 MATCH 'kanban' returned 2421 hits in that session's messages_fts
- Source database /Users/davec/.hermes/profiles/cc/state.db contains only one non-session/messages table referencing the session: session_model_usage.session_id = 4 rows
- Script iterated all tables in the source DB, PRAGMA table_info each, and counted rows where session_id or id equaled the SID, skipping sessions/messages and messages_fts tables

## Concepts
- SQLite
- FTS5 full-text search
- session migration / merge data integrity
- sqlite3 Python module

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`

_Importance: 5 · Confidence: 1_
