---
type: CommandRun
title: List SQLite tables in Hermes state database
description: Schema exploration of /Users/davec/.hermes/state.db
resource: agentmemory://observation/obs_mun3wtuy_31c48b4522cd
tags: ["SQLite database schema", "Hermes state database", "full-text search FTS", "commandrun"]
timestamp: 2026-09-29T20:06:12.771980+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

A terminal command queried the SQLite state database at /Users/davec/.hermes/state.db to list all tables. The schema supports a Hermes system with messaging, sessions, hosted room policies, delivery obligations, gateway state, and full-text search capabilities. This was a read-only schema exploration.

## Facts
- Database located at /Users/davec/.hermes/state.db
- Core tables include messages, sessions, hosted_rooms, async_delegations, delivery_obligations, gateway_heartbeats, gateway_routing, conversation_generations, compression_locks
- Hosted room tables include hosted_room_events, hosted_room_links, hosted_room_peer_reservations, hosted_room_policy_* variants, hosted_room_remote_runs, hosted_room_retired_ids, hosted_room_revoked_grants
- Full-text search tables present: messages_fts, messages_fts_trigram, and related FTS config/data/docsize/idx/src/trigram tables
- System tables: schema_version, state_meta, session_model_usage, session_turn_leases, system_prompts
- Command exit code was 0 with no errors

## Concepts
- SQLite database schema
- Hermes state database
- full-text search FTS

## Files
- `/Users/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
