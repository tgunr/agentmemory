---
type: CommandRun
title: basic-memory SQLite schema inspection revealed table name mismatch
description: Queried memory.db with plural table names that do not exist
resource: agentmemory://observation/obs_mt4dstu9_2ecf3038eaa8
tags: ["SQLite database schema", "basic-memory", "table naming convention singular vs plural", "FTS5 full-text search", "vector embeddings", "commandrun"]
timestamp: 2026-08-22T12:55:42.605525+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 5
confidence: 1
---
# Summary

An attempt to inspect basic-memory's SQLite database using plural table names (entities, relations) failed because the schema uses singular names (entity, relation). The actual table list was successfully retrieved, revealing Alembic versioning, full-text search indexes, and vector embedding tables alongside the core domain tables.

## Facts
- Database path: /Users/davec/.basic-memory/memory.db
- Queries for tables "entities" and "relations" failed with "no such table" errors
- Actual tables use singular names: entity, relation, observation, project, note_content
- Other tables include alembic_version, sqlite_sequence, and FTS5/vector embedding tables (search_index_*, search_vector_*)
- Command exit code was 1; all SELECT queries against nonexistent plural tables failed

## Concepts
- SQLite database schema
- basic-memory
- table naming convention singular vs plural
- FTS5 full-text search
- vector embeddings

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 5 · Confidence: 1_
