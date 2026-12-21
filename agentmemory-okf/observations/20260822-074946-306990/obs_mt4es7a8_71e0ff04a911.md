---
type: CommandRun
title: Verified basic-memory indexing of test note via SQLite queries
description: Entity table schema lacks a `typename` column; entity count is 132
resource: agentmemory://observation/obs_mt4es7a8_71e0ff04a911
tags: ["sqlite inspection", "basic-memory schema", "entity table", "note indexing verification", "column name mismatch (typename vs note_type)", "commandrun"]
timestamp: 2026-08-22T13:23:12.989182+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The agent queried the basic-memory SQLite database to confirm that a newly created dual-test note had been indexed by the sync process. The first query used a non-existent column `typename` and errored out, but the entity count query (132) and the title LIKE query succeeded, showing hermes-dual-test present as a note type. The schema column for type is actually `note_type`, which should be used in future queries.

## Facts
- Database inspected: /Users/davec/.basic-memory/memory.db (sqlite3, timeout 5s)
- First query failed: "Parse error in 2nd command line argument: no such column: typename" from `SELECT id, title, typename, created_at FROM entity ORDER BY created_at DESC LIMIT 5;`
- Total entity count is now 132
- Title LIKE '%dual%' OR '%test%' query returned: hermes-dual-test (note), ollama_test_results_summary, auto-sync-test-2025-12-29, Test Execution Report, Test Workflow Visualization.canvas (canvas), CRUD Operations Test, Basic Memory System Test Suite
- Result set shows `title|note_type` pairs, indicating the correct column name is note_type, not typename
- hermes-dual-test appears newest and is of type note, confirming the created file was indexed

## Concepts
- sqlite inspection
- basic-memory schema
- entity table
- note indexing verification
- column name mismatch (typename vs note_type)

## Files
- `/Users/davec/.basic-memory/memory.db`

_Importance: 4 · Confidence: 1_
