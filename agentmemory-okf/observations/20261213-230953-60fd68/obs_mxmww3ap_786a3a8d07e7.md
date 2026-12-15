---
type: FileRead
title: Read session profile migration guide
description: Accessing hermes-workspace-context documentation
resource: agentmemory://observation/obs_mxmww3ap_786a3a8d07e7
tags: ["SQLite migration", "Relational integrity", "FTS5 search index", "Session migration", "Hermes profile migration", "fileread"]
timestamp: 2026-12-14T06:48:48.049583+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the migration guide for Hermes session profiles. This document details how to manually migrate sessions using Python and SQLite to maintain data integrity and search indexes.

## Facts
- Hermes sessions are stored in a standard SQLite database (`state.db`).
- Migration is performed by copying rows between `sessions` and `messages` tables in source and target SQLite databases.
- Direct SQLite migration is preferred over JSONL export to preserve `session_id` and relational integrity.
- Migration triggers FTS5 and trigram search index updates via SQLite triggers.
- Source paths: `~/.hermes/state.db` or `~/.hermes/profiles/<source>/state.db`.
- Target paths: `~/.hermes/profiles/<target>/state.db`.

## Concepts
- SQLite migration
- Relational integrity
- FTS5 search index
- Session migration
- Hermes profile migration

## Files
- `references/session-profile-migration.md`

_Importance: 5 · Confidence: 1_
