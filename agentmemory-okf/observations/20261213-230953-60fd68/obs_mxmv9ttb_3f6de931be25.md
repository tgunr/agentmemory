---
type: discovery
title: Inspect Hermes state database schemas
description: Schema discovery via SQLite pragma for multiple profile databases
resource: agentmemory://observation/obs_mxmv9ttb_3f6de931be25
tags: ["SQLite schema inspection", "database schema discovery", "session management", "message history storage", "discovery"]
timestamp: 2026-12-14T06:03:29.711979+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent executed a shell script to inspect the table schemas of the primary Hermes state databases. This was done to understand the underlying data model for sessions and messages across different user profiles.

## Facts
- Identified three SQLite database locations: $HOME/.hermes/state.db, $HOME/.hermes/profiles/cc/state.db, and $HOME/.hermes/profiles/ai/state.db.
- The 'sessions' table contains metadata like user_id, model, input_tokens, output_tokens, and billing information.
- The 'messages' table contains conversation content including role, content, tool_calls, and reasoning details.
- Schema structure is largely consistent across different profiles, though 'profiles/ai/state.db' shows slight variations in column ordering/presence.

## Concepts
- SQLite schema inspection
- database schema discovery
- session management
- message history storage

## Files
- `$HOME/.hermes/state.db`
- `$HOME/.hermes/profiles/cc/state.db`
- `$HOME/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
