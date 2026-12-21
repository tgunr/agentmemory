---
type: file_write
title: Documented basic-memory SQLite schema in skill references
description: skill_manage wrote references/sqlite-schema.md for the basic-memory skill
resource: agentmemory://observation/obs_mtg2netp_89ed93c78455
tags: ["SQLite schema documentation", "wikilink graph edges", "entity-relation-observation model", "basic-memory", "file_write"]
timestamp: 2026-08-30T17:16:48.202837+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

An agent used skill_manage to write comprehensive SQLite schema documentation for the basic-memory skill. The file describes the four-table schema (entity, relation, observation, project), indexes, generated columns, and useful read-only queries, plus a cautionary recovery example for pruning relation rows after a wikilink backfill incident.

## Facts
- File references/sqlite-schema.md was written to skill basic-memory
- Document covers entity, relation, observation, and project tables with columns and indexes
- Live DB defaults to ~/.basic-memory/memory.db maintained by MCP watcher
- Relation table stores wikilink edges and is populated by the file-watcher
- Includes read-only SQL queries for counts, edges, folder distribution, tags, and degree
- Contains a DATA-SPECIFIC recovery DELETE example for cleaning relation table after wikilink backfill
- Output path: /Users/davec/.hermes/skills/knowledge-management/basic-memory/references/sqlite-schema.md

## Concepts
- SQLite schema documentation
- wikilink graph edges
- entity-relation-observation model
- basic-memory

## Files
- `references/sqlite-schema.md`
- `/Users/davec/.hermes/skills/knowledge-management/basic-memory/references/sqlite-schema.md`

_Importance: 5 · Confidence: 1_
