---
type: CommandRun
title: SQLite schema inspection of Hermes state databases
description: Listed tables in two Hermes state.db files via terminal/sqlite3
resource: agentmemory://observation/obs_mxypvtau_31f1a84a29da
tags: ["SQLite schema inspection", "Hermes state database", "hermes_tools.terminal", "commandrun"]
timestamp: 2026-12-22T13:05:51.894607+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

An execute_code tool call ran sqlite3 against two Hermes state databases to list their table schemas. The output reveals the structure of both the profile-specific state database and the global state database, including FTS virtual tables, session tracking, gateway state, and hosted room policy tables. This is a read-only discovery operation with no errors.

## Facts
- Executed Python code using hermes_tools.terminal to run sqlite3 '.tables' on two databases
- Database 1: /home/davec/.hermes/profiles/default/state.db contains tables: async_delegations, compression_locks, gateway_hygiene_state, gateway_routing, messages, messages_fts*, schema_version, session_model_usage, session_turn_leases, sessions, state_meta, system_prompts
- Database 2: /home/davec/.hermes/state.db contains additional tables including hosted_room_*, delivery_obligations, gateway_heartbeats, tool_attempts, worker_executions, worker_receipts, sessions_change_journal, resumable_subagents, runtime_epoch
- Command completed successfully with exit_code 0, duration 5179ms, tool_call_id call_fddbe43570932c9001ac4de2

## Concepts
- SQLite schema inspection
- Hermes state database
- hermes_tools.terminal

## Files
- `/home/davec/.hermes/profiles/default/state.db`
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
