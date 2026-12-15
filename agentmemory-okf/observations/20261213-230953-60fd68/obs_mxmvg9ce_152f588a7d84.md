---
type: file_edit
title: Update session migration documentation and pitfalls
description: Clarifying constraints for cross-profile SQLite migrations
resource: agentmemory://observation/obs_mxmvg9ce_152f588a7d84
tags: ["SQLite migration", "WAL database backup", "Schema drift", "Primary key collision", "Cross-profile migration", "file_edit"]
timestamp: 2026-12-14T06:08:29.774847+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The documentation was updated to provide explicit, safe procedures for migrating session data between Hermes profiles. This prevents common errors like database corruption from improper copies, schema mismatches, and primary key collisions during SQLite migrations.

## Facts
- `session_move.py` only moves from the current profile; it lacks a `--from` flag.
- SQLite backups must use `sqlite3 .backup` instead of `cp` to avoid torn states in WAL mode.
- Migration must intersect column sets using `pragma table_info(sessions)` to handle schema drift.
- The `messages.id` column must be omitted during insertion to prevent UNIQUE constraint collisions on autoincrement primary keys.
- ID collisions between source and target must be checked via `ATTACH` before starting.

## Concepts
- SQLite migration
- WAL database backup
- Schema drift
- Primary key collision
- Cross-profile migration

## Files
- `references/session-profile-migration.md`

_Importance: 7 · Confidence: 1_
