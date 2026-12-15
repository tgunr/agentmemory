---
type: CommandRun
title: Locate and query Hermes state.db
description: Searching for specific session history in local SQLite databases
resource: agentmemory://observation/obs_mtbd7ljz_a7160e256d41
tags: ["SQLite schema", "database discovery", "Hermes state management", "commandrun"]
timestamp: 2026-08-27T10:13:35.290509+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The agent attempted to locate the Hermes state database and find specific sessions related to project keywords. While the file location was successfully identified, the SQL query failed due to a schema mismatch regarding the 'last_active' column.

## Facts
- Multiple state.db files exist across different profiles (personal, develop, ranch, shop, default, ai, cc, ollama, systems).
- Primary database located at /Users/davec/.hermes/state.db.
- The query failed because the column 'last_active' does not exist in the 'sessions' table.
- Searching for content patterns: 'PolarQuantized' and 'tq_switch.sh'.

## Concepts
- SQLite schema
- database discovery
- Hermes state management

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
