---
type: CommandRun
title: Attempted SQLite session migration
description: Migrating user profile data to the main state database
resource: agentmemory://observation/obs_mxmwiz4m_9992d8aa3e85
tags: ["SQLite migration", "IntegrityError", "UNIQUE constraint", "database schema migration", "commandrun"]
timestamp: 2026-12-14T06:38:36.118028+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

The agent attempted to migrate sessions and messages from a specific user profile database to the global Hermes state database. The process crashed because it encountered a duplicate 'title' in the sessions table, violating a UNIQUE constraint.

## Facts
- Source DB: ~/.hermes/profiles/cc/state.db
- Target DB: ~/.hermes/state.db
- Error: sqlite3.IntegrityError: UNIQUE constraint failed: sessions.title
- The migration script failed while inserting session data due to duplicate titles in the target database.

## Concepts
- SQLite migration
- IntegrityError
- UNIQUE constraint
- database schema migration

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/state.db`
- `/tmp/migrate_cc.py`

_Importance: 6 · Confidence: 1_
