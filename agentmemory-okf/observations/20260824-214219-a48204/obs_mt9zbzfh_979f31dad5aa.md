---
type: discovery
title: Inspect SQLite database schemas
description: Comparing source and target state.db schemas
resource: agentmemory://observation/obs_mt9zbzfh_979f31dad5aa
tags: ["SQLite schema introspection", "Full-Text Search (FTS)", "Session state management", "Database migration comparison", "discovery"]
timestamp: 2026-08-26T10:57:19.130972+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 5
confidence: 1
---
# Summary

The user executed a Python script to introspect the schema of two SQLite databases to compare their structure. This provides a mapping of the internal state management system, including session tracking, message history, and full-text search (FTS) configurations.

## Facts
- Source database: ~/.hermes/state.db
- Target database: ~/.hermes/profiles/ai/state.db
- Source tables include: sessions, messages, state_meta, compression_locks, gateway_routing, session_model_usage, async_delegations, system_prompts, delivery_obligations, session_turn_leases, gateway_hygiene_state, and multiple FTS tables
- The 'sessions' table contains extensive metadata including billing, token usage, git context, and compression state
- The 'messages' table tracks role, content, reasoning, and tool calls

## Concepts
- SQLite schema introspection
- Full-Text Search (FTS)
- Session state management
- Database migration comparison

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/ai/state.db`

_Importance: 5 · Confidence: 1_
