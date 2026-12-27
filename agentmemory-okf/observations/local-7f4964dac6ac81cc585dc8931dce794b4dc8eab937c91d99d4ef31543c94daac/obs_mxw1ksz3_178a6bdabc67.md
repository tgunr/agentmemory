---
type: CommandRun
title: Inspected Hermes SQLite state database schema
description: Listed tables and column names in /home/davec/.hermes/state.db via sqlite3
resource: agentmemory://observation/obs_mxw1ksz3_178a6bdabc67
tags: ["SQLite schema inspection", "Hermes state database", "database table enumeration", "commandrun"]
timestamp: 2026-12-20T16:09:55.119223+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A terminal command enumerated all tables in the Hermes state SQLite database and printed column names for several. The output reveals a rich schema for session, message, hosted room, worker, and gateway state management, useful for understanding the persistence layer. Output was truncated before all table schemas were shown.

## Facts
- Database path: /home/davec/.hermes/state.db
- Command used .tables and sqlite_master query to enumerate tables, then pragma table_info for each
- Notable tables include: sessions, messages, hosted_room_*, compression_locks, state_meta, schema_version, worker_executions, gateway_routing, session_admissions, resumable_subagents
- sessions table columns: id, source, user_id, model, message_count, estimated_cost_usd, actual_cost_usd, git_branch, title, session_key, chat_id, and many others
- messages table columns: id, session_id, role, content, tool_call_id, timestamp, token_count, finish_reason, and others
- Tool call succeeded with status ok, duration 450ms, output truncated after messages table columns

## Concepts
- SQLite schema inspection
- Hermes state database
- database table enumeration

## Files
- `/home/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
