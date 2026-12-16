---
type: discovery
title: Inspect Hermes state.db metadata and schema
description: Querying internal SQLite database for session and routing state
resource: agentmemory://observation/obs_mto6ruo3_d593e4c26e19
tags: ["SQLite state management", "session lifecycle", "database schema versioning", "goal-oriented state", "discovery"]
timestamp: 2026-09-05T09:34:23.230726+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to inspect the internal Hermes SQLite database. This revealed the current schema version and the status of various goal-oriented sessions, helping to understand how the system tracks task progress and session lifecycle.

## Facts
- Database located at ~/.hermes/state.db
- schema_version is currently 30
- state_meta contains various goal states including 'paused', 'active', and 'done'
- Detected specific goal IDs like 'sid-healthy', 'sid-done', and 'sid-interrupt'
- Found evidence of 'ghost_session_prune_v1' and 'orphaned_compression_finalize_v1' migrations

## Concepts
- SQLite state management
- session lifecycle
- database schema versioning
- goal-oriented state

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
