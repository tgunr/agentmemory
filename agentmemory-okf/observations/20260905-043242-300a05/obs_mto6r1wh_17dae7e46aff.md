---
type: CommandRun
title: Inspect Hermes session database
description: Querying SQLite state database for recent session metadata
resource: agentmemory://observation/obs_mto6r1wh_17dae7e46aff
tags: ["SQLite database schema", "session management", "metadata inspection", "commandrun"]
timestamp: 2026-09-05T09:33:45.950603+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 4
confidence: 1
---
# Summary

Executed a Python script to inspect the schema and recent entries of the Hermes state database. This revealed the structure of session tracking, including configuration JSONs and session types (desktop vs cron).

## Facts
- Database location: ~/.hermes/state.db
- Table 'sessions' contains extensive metadata including model_config, billing, and git context.
- Recent sessions use model 'kilo-auto/free' with various reasoning configurations.
- Session identifiers include formats like '20260905_...' and 'cron_...'

## Concepts
- SQLite database schema
- session management
- metadata inspection

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
