---
type: discovery
title: Inspect SQLite FTS5 Schema and State Metadata
description: Analyzing ~/.hermes/state.db structure and FTS5 implementation
resource: agentmemory://observation/obs_mt4o6fcc_982b427500bc
tags: ["SQLite FTS5", "trigram index", "virtual table", "database schema inspection", "discovery"]
timestamp: 2026-08-22T17:46:13.157060+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

The user executed a Python script to inspect the internal structure of the Hermes state database. This revealed the use of FTS5 with trigram support and the current optimization status in metadata.

## Facts
- The database uses SQLite FTS5 for a virtual table named 'messages_fts' containing a single 'content' column.
- The 'state_meta' table contains the marker 'fts_optimize_available' set to '1'.
- The database file size is 576.3 MB.
- Multiple FTS5 shadow tables exist, including 'messages_fts_trigram' and 'messages_fts_trigram_data', indicating trigram indexing is active.

## Concepts
- SQLite FTS5
- trigram index
- virtual table
- database schema inspection

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
