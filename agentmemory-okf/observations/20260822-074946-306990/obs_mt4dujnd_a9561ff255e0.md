---
type: CommandRun
title: Inspect basic-memory SQLite database schema and row counts
description: sqlite3 inspection of /Users/davec/.basic-memory/memory.db
resource: agentmemory://observation/obs_mt4dujnd_a9561ff255e0
tags: ["SQLite", "database schema inspection", "basic-memory", "commandrun"]
timestamp: 2026-08-22T12:57:02.711690+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 3
confidence: 1
---
# Summary

Ran sqlite3 commands to inspect the basic-memory memory database. Listed tables, printed the entity schema (which includes JSON metadata and generated virtual columns), attempted to fetch recent entities but failed because the column is named title not typename, and retrieved counts showing 131 entities, 0 notes, and 8 relations.

## Facts
- Database path: /Users/davec/.basic-memory/memory.db
- Tables include: entity, note_content, observation, project, relation, alembic_version, and multiple search_index/search_vector_* tables
- Entity table schema: id INTEGER PK, title VARCHAR, note_type VARCHAR, entity_metadata JSON, content_type VARCHAR, permalink VARCHAR, file_path VARCHAR, checksum VARCHAR, created_at DATETIME, updated_at DATETIME, project_id INTEGER FK to project(id), mtime FLOAT, size INTEGER, external_id VARCHAR, plus virtual generated columns tags_json, frontmatter_status, frontmatter_type
- Query SELECT id, typename, created_at FROM entity failed: no such column typename
- Row counts: entities=131, notes=0, relations=8

## Concepts
- SQLite
- database schema inspection
- basic-memory

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 3 · Confidence: 1_
