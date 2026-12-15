---
type: CommandRun
title: Rebuild SQLite FTS indexes
description: Maintenance on Hermes AI state database
resource: agentmemory://observation/obs_mtaj1b0z_b77b157d6c04
tags: ["SQLite FTS5", "Trigram index", "Database maintenance", "commandrun"]
timestamp: 2026-08-26T20:08:53.265829+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 5
confidence: 1
---
# Summary

The agent ran a Python script to rebuild the Full-Text Search (FTS) indexes in the local SQLite state database. This was performed to ensure search functionality is optimized and verified against a set of known session IDs.

## Facts
- Target database path: ~/.hermes/profiles/ai/state.db
- Executed FTS5 rebuild commands for 'messages_fts' and 'messages_fts_trigram'
- Verified 8 specific session IDs, all were present and intact
- One session (20240824_214219_a48204) contains 3139 messages

## Concepts
- SQLite FTS5
- Trigram index
- Database maintenance

## Files
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
