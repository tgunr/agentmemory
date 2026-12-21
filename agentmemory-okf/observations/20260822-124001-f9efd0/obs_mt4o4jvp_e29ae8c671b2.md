---
type: Search
title: v23 FTS external-content migration code located in hermes_state_search.py
description: search_files for optimize-storage / v23 patterns in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4o4jvp_e29ae8c671b2
tags: ["FTS5 external-content tables", "v23 schema migration", "optimize_fts_storage", "backfill markers", "crash-window safety", "search"]
timestamp: 2026-08-22T17:44:45.730645+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

A file search for optimize-storage and v23 patterns located the FTS migration implementation in hermes_state_search.py. The code handles migrating legacy v22 inline-FTS databases to v23 external-content schema, with crash-window protection via backfill markers written before schema creation. This is relevant for understanding storage optimization and index compaction logic.

## Facts
- Pattern matched in hermes_state_search.py lines 516-753+, covering _reset_fts_index_to_empty, fts_optimize_available, and optimize_fts_storage
- v23 external-content tables use FTS5 'delete-all' special command for O(1) index reset
- Migration path: legacy v22 inline-FTS DB to v23 external-content schema, safe to re-run
- Crash safety: backfill markers written in BEGIN IMMEDIATE before empty v23 schema creation; schema uses executescript() which implicitly commits
- optimize_fts_storage skips demote when legacy and not pending, avoiding v23-shaped INSERTs against inline tables
- Search returned 215 total matches, output truncated; file path is /Users/davec/.hermes/hermes-agent/hermes_state_search.py

## Concepts
- FTS5 external-content tables
- v23 schema migration
- optimize_fts_storage
- backfill markers
- crash-window safety

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`

_Importance: 5 · Confidence: 1_
