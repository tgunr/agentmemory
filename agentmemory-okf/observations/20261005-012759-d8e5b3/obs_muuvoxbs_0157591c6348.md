---
type: discovery
title: Inspect Hermes State Database Schema
description: Analyzing sessions and model usage tables in SQLite
resource: agentmemory://observation/obs_muuvoxbs_0157591c6348
tags: ["SQLite schema", "session management", "token tracking", "billing metadata", "database indexing", "discovery"]
timestamp: 2026-10-05T06:38:16.502292+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The user queried the schema of the internal Hermes state database. This reveals the structure for session management, token accounting, and billing tracking, which is critical for understanding how the agent persists state and manages costs.

## Facts
- Database location: ~/.hermes/state.db
- Table 'sessions' contains metadata like user_id, model_config, token usage, billing info, and compression status.
- Table 'session_model_usage' tracks granular token and cost metrics per session/model/provider combination.
- The 'sessions' table includes complex indexing for activity, handoff state, and session keys.

## Concepts
- SQLite schema
- session management
- token tracking
- billing metadata
- database indexing

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
