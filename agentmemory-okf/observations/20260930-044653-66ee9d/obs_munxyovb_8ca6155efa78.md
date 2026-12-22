---
type: CommandRun
title: SQLite schema exploration of Hermes state database
description: Querying /Users/davec/.hermes/state.db for model/context/meta tables then listing all tables
resource: agentmemory://observation/obs_munxyovb_8ca6155efa78
tags: ["SQLite database schema introspection", "Hermes state database", "commandrun"]
timestamp: 2026-09-30T10:07:28.100600+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

The agent ran sqlite3 against /Users/davec/.hermes/state.db to discover the database schema, first filtering for tables matching model/context/meta and then listing all tables. This reveals a multi-feature state database with sessions, messages, model usage tracking, gateway routing, hosted rooms, and full-text search support.

## Facts
- Database path: /Users/davec/.hermes/state.db
- Tables matching model/context/meta: session_model_usage, state_meta
- Full table list includes: schema_version, sessions, messages, state_meta, compression_locks, gateway_routing, session_model_usage, async_delegations, system_prompts, delivery_obligations, session_turn_leases, gateway_hygiene_state, gateway_heartbeats, conversation_generations, hosted_rooms, hosted_room_events, and hosted_room_* policy/link/event tables
- FTS5 trigram tables present: messages_fts_trigram and associated data/idx/docsize/config tables plus triggers
- Command exited with code 0 and no error output

## Concepts
- SQLite database schema introspection
- Hermes state database

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
