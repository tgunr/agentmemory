---
type: Error
title: SQLite IntegrityError during database migration
description: Failed to copy sessions and messages between state.db files
resource: agentmemory://observation/obs_mxmvbdr4_a7f0ea9fcbde
tags: ["SQLite migration", "IntegrityError", "UNIQUE constraint", "database synchronization", "error"]
timestamp: 2026-12-14T06:04:42.208124+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

An attempt to migrate chat sessions and messages between two SQLite databases failed because of a duplicate ID in the 'messages' table. This suggests that some message IDs already exist in the target database, violating the UNIQUE constraint.

## Facts
- Attempted to migrate data from ~/.hermes/profiles/cc/state.db to ~/.hermes/state.db
- Error: sqlite3.IntegrityError: UNIQUE constraint failed: messages.id
- The script attempts to insert rows from the source 'messages' table into the target 'messages' table using existing IDs
- The error occurs at line 30 in the provided script during a message insertion

## Concepts
- SQLite migration
- IntegrityError
- UNIQUE constraint
- database synchronization

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/state.db`

_Importance: 6 · Confidence: 1_
