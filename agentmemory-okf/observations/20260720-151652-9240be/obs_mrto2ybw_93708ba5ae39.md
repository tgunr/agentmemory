---
type: CommandRun
title: Inspected agentmemory state_store.db for kv table
description: Checked state.db files for sessions/memories keys
resource: agentmemory://observation/obs_mrto2ybw_93708ba5ae39
tags: ["SQLite schema inspection", "agentmemory state store", "commandrun"]
timestamp: 2026-07-20T20:18:20.874471+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Investigated the agentmemory state store to find stored sessions/memories. The state.db file exists but has no kv table, so expected key/value session data is not present in that schema. Further schema inspection is needed to locate session storage.

## Facts
- Path /Users/davec/data/agentmemory/data/state_store.db is a directory containing state.db* files
- Loop over state.db* files returned no rows for kv table with mem:% or %sessions% keys
- sqlite3 state.db .tables produced no table listing
- Query "SELECT substr(key,1,30)... FROM kv" failed with "no such table: kv"

## Concepts
- SQLite schema inspection
- agentmemory state store

## Files
- `/Users/davec/data/agentmemory/data/state_store.db/state.db`

_Importance: 3 · Confidence: 1_
