---
type: CommandRun
title: sqlite3 FTS5 schema inspection on hermes state.db
description: Failed session_id query, succeeded in showing messages_fts schema
resource: agentmemory://observation/obs_muxu8esq_5f12b4277fb9
tags: ["SQLite FTS5 external content table", "full-text search schema", "commandrun"]
timestamp: 2026-10-07T08:20:44.904757+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

Attempted to query message sessions matching 'imgtagplus' from the Hermes worker state database, but the messages_fts FTS5 table does not contain a session_id column, causing a parse error. A fallback command successfully revealed the table schema, showing it is an external-content FTS5 table backed by messages_fts_src with rowid 'id', which means session metadata must be joined from the source table rather than queried directly from the FTS index.

## Facts
- Database path: ~/.hermes/profiles/worker/state.db
- messages_fts is an FTS5 virtual table with columns: content, tool_name, tool_calls
- External content table is messages_fts_src with content_rowid='id'
- First query errored: no such column: session_id in messages_fts
- Search term used: 'imgtagplus'
- Exit code was 0 despite the parse error on the first statement

## Concepts
- SQLite FTS5 external content table
- full-text search schema

## Files
- `~/.hermes/profiles/worker/state.db`

_Importance: 5 · Confidence: 1_
