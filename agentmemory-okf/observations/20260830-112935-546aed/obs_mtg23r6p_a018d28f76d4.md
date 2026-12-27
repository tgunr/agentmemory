---
type: CommandRun
title: Inspect basic-memory SQLite schema (entity, relation, observation, project)
description: Queried /Users/davec/.basic-memory/memory.db via sqlite3 .schema
resource: agentmemory://observation/obs_mtg23r6p_a018d28f76d4
tags: ["SQLite schema", "basic-memory database", "entity-relation-observation model", "commandrun"]
timestamp: 2026-08-30T17:01:31.074662+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 3
confidence: 1
---
# Summary

Inspected the basic-memory SQLite database schema to understand its core tables. The schema defines entities, relations between entities, observations attached to entities, and projects, with foreign keys and cascade deletes linking them. This provides the structural foundation for how memory data is stored and queried.

## Facts
- Database path: /Users/davec/.basic-memory/memory.db
- entity table: id, title, note_type, entity_metadata JSON, content_type, permalink, file_path, checksum, created_at, updated_at, project_id, mtime, size, external_id, plus generated tags_json/frontmatter_status/frontmatter_type and created_by/last_updated_by
- entity has FK to project (project_id), unique (file_path, project_id), unique external_id, unique (permalink, project_id) for markdown text
- relation table: id, from_id, to_id (nullable), to_name, relation_type, context, project_id; unique (from_id, to_name, relation_type) and (from_id, to_id, relation_type); FKs to entity with cascade delete
- observation table: id, entity_id, content, category, context, tags JSON default '[]', project_id; FK to entity with cascade delete
- project table: id, name (unique), description, permalink (unique), path, is_active, is_default, created_at, updated_at, last_scan_timestamp, last_file_count, external_id

## Concepts
- SQLite schema
- basic-memory database
- entity-relation-observation model

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 3 · Confidence: 1_
