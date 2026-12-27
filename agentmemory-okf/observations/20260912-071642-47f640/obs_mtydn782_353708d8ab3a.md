---
type: CommandRun
title: Inspected Hermes state.db sessions schema
description: Listed tables and sessions PRAGMA table_info via sqlite3
resource: agentmemory://observation/obs_mtydn782_353708d8ab3a
tags: ["SQLite database schema", "sessions table", "Hermes state database", "PRAGMA table_info", "commandrun"]
timestamp: 2026-09-12T12:44:25.293978+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 against ~/.hermes/state.db to list all tables and inspect the sessions schema via PRAGMA table_info. The sessions table contains 58 columns covering session identity, timing, token usage and costs, billing, git metadata, handoff state, and compression recovery fields. This reveals the full session data model used by the Hermes system.

## Facts
- Database located at ~/.hermes/state.db
- Tables include sessions, messages, hosted_rooms, async_delegations, delivery_obligations, gateway_heartbeats, system_prompts, schema_version, and many hosted_room_* tables
- sessions table has 58 columns (id through tool_names)
- sessions.id is TEXT PRIMARY KEY; started_at is REAL NOT NULL
- Token tracking columns: input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, reasoning_tokens
- Cost/billing columns: estimated_cost_usd, actual_cost_usd, cost_status, billing_provider, billing_base_url, billing_mode
- Compression state columns: compression_failure_cooldown_until, compression_failure_error, compression_fallback_streak, compression_ineffective_count, compression_recovery_deadline
- Git metadata columns: git_branch, git_repo_root, git_metadata_generation

## Concepts
- SQLite database schema
- sessions table
- Hermes state database
- PRAGMA table_info

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
