---
type: discovery
title: Inspect Hermes state database schema
description: Exploring ~/.hermes/profiles/default/state.db
resource: agentmemory://observation/obs_mto6rebf_531dc9c74a63
tags: ["SQLite schema inspection", "session management", "token usage tracking", "database migrations", "discovery"]
timestamp: 2026-09-05T09:34:02.039556+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

Executed a Python script to inspect the SQLite schema of the Hermes profile state database. Discovered the detailed structure of the sessions table, which tracks token usage, cost, and compression metadata.

## Facts
- Database contains multiple tables including sessions, messages, and system_prompts
- sessions table has extensive columns for billing, usage (tokens), git metadata, and compression state
- sessions table is currently empty (count: 0)
- state_meta shows migration versions: ghost_session_prune_v1 and orphaned_compression_finalize_v1

## Concepts
- SQLite schema inspection
- session management
- token usage tracking
- database migrations

## Files
- `~/.hermes/profiles/default/state.db`

_Importance: 5 · Confidence: 1_
