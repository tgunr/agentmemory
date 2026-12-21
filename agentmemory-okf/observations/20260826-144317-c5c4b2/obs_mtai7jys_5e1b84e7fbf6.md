---
type: CommandRun
title: Inspected SQLite FTS triggers in Hermes state databases
description: Compared profile ai state.db with global state.db for messages_fts triggers
resource: agentmemory://observation/obs_mtai7jys_5e1b84e7fbf6
tags: ["SQLite FTS5 triggers", "messages_fts", "messages_fts_trigram", "state_meta", "fts_rebuild_high_water", "fts_rebuild_progress", "Python sqlite3", "commandrun"]
timestamp: 2026-08-26T19:45:45.170067+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 6
confidence: 1
---
# Summary

A code execution inspected SQLite triggers for full-text search indexes in two Hermes state databases. It showed that the profile ai database uses simpler unconditional FTS trigger logic, while the global database includes rebuild-range guards based on state_meta values. This matters for understanding search index consistency and future FTS migrations.

## Facts
- Executed a Python sqlite3 script to list FTS-related triggers in ~/.hermes/profiles/ai/state.db and ~/.hermes/state.db.
- The profile ai database has triggers messages_fts_insert, messages_fts_delete, messages_fts_update, messages_fts_trigram_insert, messages_fts_trigram_delete, and messages_fts_trigram_update.
- Profile ai triggers maintain messages_fts and messages_fts_trigram by indexing content, tool_name, and tool_calls, with update triggers deleting and reinserting the changed rowid.
- Global database triggers use state_meta keys fts_rebuild_high_water and fts_rebuild_progress to guard FTS inserts, deletes, and updates during rebuilds.
- Global messages_fts_insert inserts new.content, new.tool_name, and new.tool_calls directly; delete and update use the FTS5 delete command syntax for the old row.
- The global trigram insert output was truncated after a condition that excludes tool-role rows and references the FTS rebuild high-water marker.

## Concepts
- SQLite FTS5 triggers
- messages_fts
- messages_fts_trigram
- state_meta
- fts_rebuild_high_water
- fts_rebuild_progress
- Python sqlite3

## Files
- `~/.hermes/profiles/ai/state.db`
- `~/.hermes/state.db`

_Importance: 6 · Confidence: 1_
