---
type: CommandRun
title: Inspected OpenWarp SQLite agent_conversations schema
description: Terminal query on warp.sqlite found 36 conversation rows with JSON-persisted data.
resource: agentmemory://observation/obs_muctccnh_791b0fd50a9d
tags: ["SQLite schema inspection", "agent_conversations", "conversation_data JSON", "local persistence", "OpenWarp", "commandrun"]
timestamp: 2026-09-22T15:12:39.435013+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A terminal inspection queried the local OpenWarp SQLite database's agent_conversations table. It confirmed the table stores conversation IDs and JSON payloads, with 36 rows, and recent payloads show empty usage and tool statistics. This helps clarify how conversation state is persisted locally.

## Facts
- Database path: /Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite
- agent_conversations schema: id INTEGER primary key, conversation_id TEXT, conversation_data TEXT, last_modified_at TIMESTAMP default CURRENT_TIMESTAMP.
- Recent rows showed ids 39, 38, and 37 with conversation UUIDs and conversation_data JSON starting with an empty server_conversation_token.
- Recent conversation_data JSON contained zero usage and tool statistics: was_summarized false, context_window_usage 0.0, credits_spent 0.0, empty token_usage, and zero command/read/grep/file/apply stats.
- The query returned 36 rows in agent_conversations; no explicit kilo-auto match result was shown in the output.

## Concepts
- SQLite schema inspection
- agent_conversations
- conversation_data JSON
- local persistence
- OpenWarp

## Files
- `/Users/davec/Library/Application Support/dev.openwarp.OpenWarp/warp.sqlite`

_Importance: 2 · Confidence: 1_
