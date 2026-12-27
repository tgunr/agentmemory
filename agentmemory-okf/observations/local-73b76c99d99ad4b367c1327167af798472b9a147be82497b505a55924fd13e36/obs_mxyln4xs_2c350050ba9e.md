---
type: CommandRun
title: Inspect Hermes state.db sessions schema (query failed on created_at)
description: Attempted to list recent sessions from ~/.hermes/state.db
resource: agentmemory://observation/obs_mxyln4xs_2c350050ba9e
tags: ["SQLite schema inspection", "Hermes state.db", "commandrun"]
timestamp: 2026-12-22T11:07:08.608736+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the Hermes state database and confirmed it exists with multiple tables. The attempted query against sessions failed because created_at is not a column, so the sessions schema must be inspected before retrying.

## Facts
- Database path: /home/davec/.hermes/state.db, size ~884MB
- Tables include async_delegations, compression_locks, messages, messages_fts variants, gateway_*, hosted_room_*
- Query failed: no such column: created_at in sessions table
- Exit code 0 (sqlite3 printed error but command completed)

## Concepts
- SQLite schema inspection
- Hermes state.db

## Files
- `/home/davec/.hermes/state.db`

_Importance: 2 · Confidence: 1_
