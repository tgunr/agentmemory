---
type: file_edit
title: Update Hermes workspace context for session migration and profile retirement
description: Patching documentation regarding SQLite migration constraints and profile lifecycle
resource: agentmemory://observation/obs_mxmwnx5u_1926896d9a7d
tags: ["SQLite migration", "FTS5 search index rebuild", "schema drift", "profile retirement", "UNIQUE constraint handling", "file_edit"]
timestamp: 2026-12-14T06:42:26.850270+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The workspace documentation was updated to provide critical technical constraints for migrating SQLite sessions between profiles. It adds specific SQL commands for FTS5 rebuilding and clarifies the correct procedure for retiring profiles to prevent data loss and schema mismatches.

## Facts
- Migration between different profiles requires intersecting column sets via PRAGMA table_info and dropping messages.id to avoid UNIQUE constraints.
- sessions.id and sessions.title are both UNIQUE; colliding titles must be suffixed.
- FTS5 index must be rebuilt manually after bulk inserts: `insert into messages_fts(messages_fts) values('rebuild');`
- Profile retirement procedure: migrate sessions first, then move profile directory to `~/.hermes/_retired/`.
- Gateway recreates empty profile skeletons automatically; platform adapter configuration lives in root `config.yaml`.

## Concepts
- SQLite migration
- FTS5 search index rebuild
- schema drift
- profile retirement
- UNIQUE constraint handling

## Files
- `hermes-workspace-context`

_Importance: 7 · Confidence: 1_
