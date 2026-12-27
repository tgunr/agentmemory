---
type: CommandRun
title: Inspected Hermes SQLite database schemas across profiles
description: Listed ~/.hermes/*.db and dumped table names from each state.db via sqlite3
resource: agentmemory://observation/obs_mxyt4s4j_76979ee0dd05
tags: ["SQLite database schema inspection", "Hermes profiles state.db", "FTS5 full-text search", "commandrun"]
timestamp: 2026-12-22T14:36:49.123321+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to enumerate Hermes SQLite databases and introspect their schemas, revealing a multi-profile storage layout under /home/davec/.hermes with shared core tables (sessions, messages, gateway_routing) plus profile-specific extensions like worker_executions and full-text search indexes. This documents the Hermes database structure for future memory operations.

## Facts
- Command: ls -la ~/.hermes/*.db ~/.hermes/profiles/*/*.db 2>/dev/null | head; python3 script iterating over /home/davec/.hermes/state.db and /home/davec/.hermes/profiles/*/state.db, printing tables via sqlite_master
- Databases found include kanban.db and per-profile state.db/projects.db for profiles: default, systems, ctc, 3cl, free
- Common tables across state.db files: schema_version, sessions, messages, system_prompts, gateway_routing, session_model_usage, state_meta, compression_locks, session_turn_leases, async_delegations
- Several profiles include messages_fts full-text search tables (FTS5 with _data, _idx, _docsize, _config, _trigram variants)
- Profile-specific tables: ctc has runtime_epoch, session_admissions, worker_executions, worker_receipts, resumable_subagents; 3cl has tool_attempts, sessions_change_journal
- Top-level /home/davec/.hermes/state.db additionally has hosted_rooms, hosted_room_events, hosted_room_links, gateway_hygiene_state, gateway_heartbeats, conversation_generations, delivery_obligations

## Concepts
- SQLite database schema inspection
- Hermes profiles state.db
- FTS5 full-text search

## Files
- `/home/davec/.hermes/state.db`
- `/home/davec/.hermes/profiles/default/state.db`
- `/home/davec/.hermes/profiles/systems/state.db`
- `/home/davec/.hermes/profiles/ctc/state.db`
- `/home/davec/.hermes/profiles/3cl/state.db`
- `/home/davec/.hermes/profiles/free/state.db`

_Importance: 5 · Confidence: 1_
