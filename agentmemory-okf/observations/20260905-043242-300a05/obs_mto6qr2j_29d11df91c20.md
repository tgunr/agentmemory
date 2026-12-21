---
type: CommandRun
title: Inspect Hermes default profile SQLite state database
description: Queried ~/.hermes/profiles/default/state.db and listed tables plus row counts
resource: agentmemory://observation/obs_mto6qr2j_29d11df91c20
tags: ["SQLite schema inspection", "Hermes profile state database", "FTS5 virtual tables", "commandrun"]
timestamp: 2026-09-05T09:33:31.912640+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the Hermes default profile SQLite state database to check its schema and record counts. It found the expected tables but zero sessions and messages, and no events table, indicating the profile state is currently empty or not yet populated.

## Facts
- Database path expanded from ~/.hermes/profiles/default/state.db and existed non-empty
- Tables present: schema_version, system_prompts, sessions, messages, sqlite_sequence, session_model_usage, state_meta, gateway_routing, gateway_hygiene_state, compression_locks, session_turn_leases, async_delegations, and messages_fts plus its FTS5 shadow tables
- sessions count is 0 and messages count is 0
- The events table does not exist; query returned "no such table: events"
- Command exited with code 0 and no error

## Concepts
- SQLite schema inspection
- Hermes profile state database
- FTS5 virtual tables

## Files
- `~/.hermes/profiles/default/state.db`

_Importance: 2 · Confidence: 1_
