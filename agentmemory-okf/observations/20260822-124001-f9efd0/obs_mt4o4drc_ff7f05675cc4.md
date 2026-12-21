---
type: Search
title: Found v23 FTS storage migration logic in hermes_state_search.py
description: Searched *.py for optimize-storage/v23/compact-layout/migrate-search-index patterns in hermes-agent
resource: agentmemory://observation/obs_mt4o4drc_ff7f05675cc4
tags: ["FTS5 external-content tables", "v23 schema migration", "legacy inline-FTS optimization", "backfill markers", "crash window management", "SQLite full-text search", "search"]
timestamp: 2026-08-22T17:44:37.798012+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

A file search for storage optimization and v23 migration patterns revealed that hermes_state_search.py manages migration from legacy inline-FTS to v23 external-content FTS5 schema. The code handles crash safety by writing backfill markers before schema creation, and provides methods to check if optimization is needed and to reset the FTS index. Results were truncated, indicating more matches exist across the codebase.

## Facts
- File /Users/davec/.hermes/hermes-agent/hermes_state_search.py contains v23 external-content FTS5 table management
- Method _reset_fts_index_to_empty deletes every indexed row from v23 external-content tables using FTS5 'delete-all' command (O(1))
- fts_optimize_available returns True when DB is legacy inline-FTS that can optimize to v23 external-content schema, or when a previous optimize run was interrupted
- Markers are written in same BEGIN IMMEDIATE as demote, before empty v23 schema is created, to close crash window where trash + empty v23 tables exist with no backfill claim
- optimize_fts_storage skips demote for legacy DBs without pending markers and would attempt v23-shaped INSERTs against inline table forever
- Schema creation uses executescript and cannot run inside that transaction (issues implicit COMMIT)
- Search results were truncated; total_count 198, only first file shown

## Concepts
- FTS5 external-content tables
- v23 schema migration
- legacy inline-FTS optimization
- backfill markers
- crash window management
- SQLite full-text search

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`

_Importance: 5 · Confidence: 1_
