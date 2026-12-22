---
type: CommandRun
title: Inspected hermes state.db schema for messages and sessions tables
description: Ran sqlite3 .schema against ~/.hermes/state.db
resource: agentmemory://observation/obs_mxxx8bdk_8f31b3538fc7
tags: ["SQLite schema", "message store", "session management", "hermes state database", "commandrun"]
timestamp: 2026-12-21T23:43:46.328121+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 4
confidence: 1
---
# Summary

Ran a sqlite3 schema inspection against ~/.hermes/state.db to view the messages and sessions table definitions. The output reveals a message store with extensive metadata for tool calls, reasoning content, compaction flags, and display ordering, plus a sessions table tracking usage, cost, and lifecycle metadata. This is likely the persistence layer for a conversation or agent state management system named hermes.

## Facts
- Database at ~/.hermes/state.db contains messages and sessions tables
- messages table has 30+ columns including role, content, tool_calls, reasoning, compacted, display_order, message_uid, absorbed_message_uids
- sessions table tracks model, token counts, billing/cost info, handoff state, archived flag, and lifecycle timestamps
- Indexes support session-based queries, display pagination, active/compacted filtering, and platform_message_id lookups
- Command completed successfully with status ok and 129ms duration

## Concepts
- SQLite schema
- message store
- session management
- hermes state database

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
