---
type: FileRead
title: Read Session Profile Migration Guide
description: Viewing documentation for migrating Hermes sessions via SQLite
resource: agentmemory://observation/obs_mxmvewr7_461e4c71122c
tags: ["SQLite migration", "relational integrity", "FTS5 search index", "trigram search", "database schema introspection", "session migration", "fileread"]
timestamp: 2026-12-14T06:07:26.803207+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user retrieved the migration guide for Hermes session profiles. This document outlines a manual SQLite-based method to move sessions between profiles to maintain relational integrity and search indexing.

## Facts
- Hermes uses SQLite databases (`state.db`) to store sessions and messages.
- Migration is performed by copying rows between source and target `state.db` files.
- Direct SQLite migration is preferred over JSONL export/import as it preserves relational integrity and triggers FTS5/trigram index updates.
- Migration requires copying both `sessions` and `messages` tables for a specific `session_id`.
- Source path: `~/.hermes/state.db` or `~/.hermes/profiles/<source>/state.db`
- Target path: `~/.hermes/profiles/<target>/state.db`

## Concepts
- SQLite migration
- relational integrity
- FTS5 search index
- trigram search
- database schema introspection
- session migration

## Files
- `references/session-profile-migration.md`

_Importance: 5 · Confidence: 1_
