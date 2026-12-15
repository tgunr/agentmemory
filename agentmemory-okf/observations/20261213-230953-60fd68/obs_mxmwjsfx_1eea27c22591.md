---
type: CommandRun
title: Migrate worker sessions to main state database
description: Consolidating SQLite databases and rebuilding FTS index
resource: agentmemory://observation/obs_mxmwjsfx_1eea27c22591
tags: ["SQLite migration", "FTS rebuild", "data consolidation", "collision detection", "commandrun"]
timestamp: 2026-12-14T06:39:14.109384+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 6
confidence: 1
---
# Summary

A custom Python script was executed to migrate session and message data from a retired worker directory to the primary Hermes state database. The process included collision detection for session titles and a subsequent FTS rebuild to ensure search integrity.

## Facts
- Migrated 5 sessions and 1338 messages from a retired worker database to ~/.hermes/state.db
- Implemented title de-duplication logic to handle session name collisions
- Rebuilt the messages_fts Full-Text Search index after migration
- Successfully handled specific session titles like 'Fix XMP sidecar stem collision...'

## Concepts
- SQLite migration
- FTS rebuild
- data consolidation
- collision detection

## Files
- `~/.hermes/state.db`
- `~/.hermes/_retired/worker-*/state.db`
- `/tmp/migrate_worker.py`

_Importance: 6 · Confidence: 1_
