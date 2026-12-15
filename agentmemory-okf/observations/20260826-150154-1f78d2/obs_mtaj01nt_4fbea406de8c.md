---
type: CommandRun
title: Migrate chat sessions between SQLite databases
description: Transferring specific session data and messages from source to target DB
resource: agentmemory://observation/obs_mtaj01nt_4fbea406de8c
tags: ["SQLite migration", "Data migration", "Primary key collision handling", "ID remapping", "commandrun"]
timestamp: 2026-08-26T20:07:54.468675+00:00
source: agentmemory
session_id: 20260826_150154_1f78d2
importance: 6
confidence: 1
---
# Summary

A Python script was executed to migrate specific conversation sessions from a global state database to a profile-specific database. The script handles schema mapping, JSON field initialization for model configurations, and ID offsetting to maintain referential integrity without collisions.

## Facts
- Source DB: ~/.hermes/state.db
- Target DB: ~/.hermes/profiles/ai/state.db
- Successfully moved 7 sessions containing various message counts (e.g., 21, 240, 3139 msgs).
- Skipped session 20260826_035235_b6afaf because it already exists in target.
- Implemented ID remapping logic to prevent primary key collisions in the 'messages' table.

## Concepts
- SQLite migration
- Data migration
- Primary key collision handling
- ID remapping

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 6 · Confidence: 1_
