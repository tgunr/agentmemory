---
type: CommandRun
title: SQLite schema and data inspection of Hermes state databases
description: executed Python script comparing develop and default state.db
resource: agentmemory://observation/obs_mupx6ocq_72f8827795e8
tags: ["SQLite", "database schema inspection", "session_model_usage", "Hermes state database", "SQLite indexes", "commandrun"]
timestamp: 2026-10-01T19:21:13.414337+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a Python SQLite inspection script against two Hermes state databases to compare schema, indexes, row counts, and session ID overlap. Found no overlapping session IDs between develop (50 session_model_usage rows) and default (2459 rows), and verified various indexes on messages and sessions tables plus empty auxiliary tables.

## Facts
- Connected to /Users/davec/.hermes/profiles/develop/state.db and /Users/davec/.hermes/state.db
- session_model_usage schema: session_id TEXT, model TEXT, billing_provider TEXT, billing_base_url TEXT, billing_mode TEXT, task TEXT, api_call_count INTEGER, input_tokens INTEGER, output_tokens INTEGER, cache_read_tokens INTEGER, cache_write_tokens INTEGER, reasoning_tokens INTEGER, estimated_cost_usd REAL, actual_cost_usd REAL, cost_status TEXT, cost_source TEXT, first_seen REAL, last_seen REAL
- develop session_model_usage rows: 50; default session_model_usage rows: 2459
- Session ID overlap between develop and default: 0 (no shared session IDs)
- Indexes on messages/sessions include idx_messages_session, idx_sessions_source, idx_sessions_started, idx_messages_session_active, idx_sessions_effective_activity, idx_messages_display_page, and others
- Tables async_delegations, delivery_obligations, conversation_generations, session_turn_leases have 0 rows; compression_locks query was truncated
- async_delegations columns include origin_session, origin_ui_session_id, parent_session_id, origin_session_id
- delivery_obligations and conversation_generations use session_key rather than session_id

## Concepts
- SQLite
- database schema inspection
- session_model_usage
- Hermes state database
- SQLite indexes

## Files
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
