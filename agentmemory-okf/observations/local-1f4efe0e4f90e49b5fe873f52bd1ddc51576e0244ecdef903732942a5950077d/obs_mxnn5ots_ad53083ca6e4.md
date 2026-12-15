---
type: discovery
title: Inspect Hermes state database schema
description: Examining session and model usage tables in SQLite
resource: agentmemory://observation/obs_mxnn5ots_ad53083ca6e4
tags: ["SQLite schema", "token tracking", "session management", "billing metrics", "discovery"]
timestamp: 2026-12-14T19:04:05.872484+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The user ran SQLite commands to inspect the schema of the Hermes state database. This reveals the structure for tracking session history, token consumption, and cost metrics.

## Facts
- Database location: ~/.hermes/state.db
- Table 'session_model_usage' tracks token usage (input, output, cache, reasoning), costs, and billing details per session/model.
- Table 'sessions' stores core session metadata including model config, token counts, parent session IDs, and various lifecycle flags (archived, pinned, etc.).
- Primary key for 'session_model_usage' is a composite of session_id, model, billing_provider, billing_base_url, billing_mode, and task.

## Concepts
- SQLite schema
- token tracking
- session management
- billing metrics

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
