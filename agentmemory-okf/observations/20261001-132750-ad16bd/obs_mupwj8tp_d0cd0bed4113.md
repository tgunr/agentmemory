---
type: CommandRun
title: Inspected Hermes state database sessions schema
description: sqlite3 query on ~/.hermes/profiles/develop/state.db
resource: agentmemory://observation/obs_mupwj8tp_d0cd0bed4113
tags: ["SQLite database schema", "Hermes state database", "session tracking", "full-text search (FTS)", "compression tracking", "billing/cost tracking", "commandrun"]
timestamp: 2026-10-01T19:03:00.203094+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran sqlite3 against the Hermes develop profile state database to inspect the sessions table schema and list all tables. The sessions table tracks session metadata including model usage, token/cost billing, git context, compression state, and archival/pinning flags across 62 columns. The database also contains full-text search tables for messages and supporting tables for compression locks, session model usage, delivery obligations, and gateway state.

## Facts
- Database path: ~/.hermes/profiles/develop/state.db
- sessions table has 62 columns (indices 0-61), with id as TEXT primary key
- sessions columns include source, user_id, model, input/output tokens, estimated_cost_usd, actual_cost_usd, git_branch, git_repo_root, compression_* fields, profile_name, pinned, hidden, archived
- Additional tables: messages, messages_fts*, session_model_usage, compression_locks, conversation_generations, delivery_obligations, gateway_heartbeats, gateway_routing, gateway_hygiene_state, async_delegations, system_prompts, state_meta
- Command exit code: 0, no errors

## Concepts
- SQLite database schema
- Hermes state database
- session tracking
- full-text search (FTS)
- compression tracking
- billing/cost tracking

## Files
- `~/.hermes/profiles/develop/state.db`

_Importance: 5 · Confidence: 1_
