---
type: CommandRun
title: Inspect Hermes desktop directory and state database schema
description: Investigating local storage and database structure
resource: agentmemory://observation/obs_mtydwk0s_0a496c297424
tags: ["SQLite schema inspection", "Local state management", "database schema", "SQLite", "commandrun"]
timestamp: 2026-09-12T12:51:41.778971+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to inspect the Hermes desktop directory and the internal SQLite state database. This was done to understand the local file structure and the schema/content of message and session usage tables.

## Facts
- Command explored ~/.hermes/desktop/ contents
- Queried sqlite3 schema for 'messages' table in ~/.hermes/state.db
- Retrieved sample data from 'session_model_usage' table in ~/.hermes/state.db
- Command output redirected to /tmp/ku_d.txt

## Concepts
- SQLite schema inspection
- Local state management
- database schema
- SQLite

## Files
- `~/.hermes/desktop/`
- `~/.hermes/state.db`
- `/tmp/ku_d.txt`

_Importance: 4 · Confidence: 1_
