---
type: CommandRun
title: Inspect Hermes state.db message schema and session counts
description: SQLite queries against ~/.hermes/state.db for session matching 9c91fbd and the messages table schema
resource: agentmemory://observation/obs_mxu3yjy2_a828a55d0fcf
tags: ["SQLite schema inspection", "Hermes agent state database", "message storage schema", "conversation compaction", "tool message indexing", "commandrun"]
timestamp: 2026-12-19T07:41:03.482683+00:00
source: agentmemory
session_id: local-0889cb00142390b42537d8b3b6d47abc98b29330877c8f3fdfa97458de71f8a2
importance: 4
confidence: 1
---
# Summary

An agent inspected its local Hermes SQLite database to understand message storage and activity in a specific session. The query revealed a heavily instrumented messages table with display, compression, and tool-call linkage metadata, useful for diagnosing conversation state and compaction behavior.

## Facts
- Message counts for the session matching 9c91fbd: 31 assistant messages (6870 chars), 41 tool messages (44482 chars), 2 user messages (362 chars).
- The messages table includes columns id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, reasoning_content, reasoning_details, codex_reasoning_items, codex_message_items, platform_message_id, observed, active, compacted, effect_disposition, api_content, display_kind, display_metadata, _compressed_summary, display_identity, display_order, message_uid, absorbed_message_uids, tool_call_uids, and tool_call_uid.
- Schema includes indexes idx_messages_session, idx_messages_platform_msg_id, idx_messages_session_active, idx_messages_active_null, idx_messages_session_id, idx_messages_assistant_calls_by_session, idx_messages_display_page, idx_messages_display_backfill, idx_messages_display_identity, and idx_messages_session_uid.
- Command exited 0 with no error; duration 2372 ms.

## Concepts
- SQLite schema inspection
- Hermes agent state database
- message storage schema
- conversation compaction
- tool message indexing

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
