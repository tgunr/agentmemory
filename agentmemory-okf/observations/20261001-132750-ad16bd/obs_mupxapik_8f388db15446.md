---
type: CommandRun
title: SQLite state.db FTS and migration verification
description: Post-migration integrity check on Hermes state database
resource: agentmemory://observation/obs_mupxapik_8f388db15446
tags: ["SQLite FTS5", "database migration verification", "trigram index", "commandrun"]
timestamp: 2026-10-01T19:24:21.546475+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Verified FTS indexes are populated and functional after migration, and confirmed 6 expected empty stub sessions. Migrated sessions show 2 messages each, suggesting user/assistant pairs. Overall database contains 1848 sessions.

## Facts
- messages_fts has 142439 rows; messages_fts_trigram has 76388 rows
- FTS search 'classification' returns 413 hits; trigram search 'CameraGrid' returns 127 hits
- 6 empty stub sessions (0 messages) exist for /Users/davec/projects/Develop and are expected
- Sample migrated sessions each contain exactly 2 messages
- Total sessions in default database: 1848

## Concepts
- SQLite FTS5
- database migration verification
- trigram index

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
