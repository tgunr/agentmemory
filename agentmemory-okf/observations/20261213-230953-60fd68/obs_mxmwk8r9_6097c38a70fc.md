---
type: CommandRun
title: Migrate Hermes profiles to central state database
description: Merging 'ai' and 'designer' profile SQLite databases into global state
resource: agentmemory://observation/obs_mxmwk8r9_6097c38a70fc
tags: ["SQLite migration", "FTS rebuild", "data deduplication", "profile management", "commandrun"]
timestamp: 2026-12-14T06:39:35.253914+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

A custom Python script was executed to merge session and message data from individual profile SQLite databases into the central ~/.hermes/state.db. This ensures continuity of history across different Hermes profiles while avoiding ID and title collisions.

## Facts
- Migrated 103 sessions and 26,291 messages from 'ai' profile.
- Migrated 3 sessions and 241 messages from 'designer' profile (2 sessions skipped due to ID collision).
- Session titles were sanitized/renamed to prevent collisions (e.g., adding profile suffix).
- Full-Text Search (FTS) index on messages_fts was rebuilt after migration.

## Concepts
- SQLite migration
- FTS rebuild
- data deduplication
- profile management

## Files
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/profiles/designer/state.db`
- `~/.hermes/state.db`
- `/tmp/migrate_ai_designer.py`

_Importance: 7 · Confidence: 1_
