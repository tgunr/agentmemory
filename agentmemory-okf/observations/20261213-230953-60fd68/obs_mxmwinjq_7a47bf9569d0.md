---
type: CommandRun
title: Database Migration Script Failure
description: Attempting to migrate session and message data between SQLite databases
resource: agentmemory://observation/obs_mxmwinjq_7a47bf9569d0
tags: ["SQLite migration", "IntegrityError", "UNIQUE constraint", "database schema synchronization", "commandrun"]
timestamp: 2026-12-14T06:38:21.110299+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

A Python script was executed to migrate sessions and messages from a profile-specific database to a global state database. The migration failed during the message insertion phase due to a primary key collision on the 'messages.id' column.

## Facts
- Source DB: ~/.hermes/profiles/cc/state.db
- Target DB: ~/.hermes/state.db
- Total sessions in source: 104
- Collision detected: session ID '20260730_052105_b2cb06' already exists in target
- Error: sqlite3.IntegrityError: UNIQUE constraint failed: messages.id

## Concepts
- SQLite migration
- IntegrityError
- UNIQUE constraint
- database schema synchronization

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/state.db`
- `/tmp/migrate_cc.py`

_Importance: 6 · Confidence: 1_
