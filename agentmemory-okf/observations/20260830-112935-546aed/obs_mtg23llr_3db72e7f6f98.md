---
type: CommandRun
title: Inspected both Basic Memory SQLite databases
description: Checked sqlite3 CLI availability and table/row counts for two memory.db locations
resource: agentmemory://observation/obs_mtg23llr_3db72e7f6f98
tags: ["Basic Memory", "SQLite", "memory.db", "sqlite schema", "alembic_version migration", "vector search index", "commandrun"]
timestamp: 2026-08-30T17:01:23.866399+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

The command checked whether sqlite3 exists and inspected both candidate Basic Memory SQLite databases. The two files differ substantially in size and entity count, with the larger /Users/davec/.basic-memory/memory.db holding more entities, while observation and relation counts match. This helps identify which memory database is active and whether storage is duplicated across locations.

## Facts
- sqlite3 CLI is available at /usr/bin/sqlite3
- /Users/davec/.config/basic-memory/memory.db is 5,296,128 bytes, modified Aug 29 04:55
- The config-location DB contains tables: alembic_version, relation, observation, project, entity, note_content, and several search_index/search_vector tables
- /Users/davec/.config/basic-memory/memory.db has 131 entity rows, 21 observation rows, and 8 relation rows
- /Users/davec/.basic-memory/memory.db is 57,204,736 bytes, modified Aug 30 11:53
- The alternate-location DB has the same table set and also contains 188 entity rows, 21 observation rows, and 8 relation rows

## Concepts
- Basic Memory
- SQLite
- memory.db
- sqlite schema
- alembic_version migration
- vector search index

## Files
- `/Users/davec/.config/basic-memory/memory.db`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 4 · Confidence: 1_
