---
type: CommandRun
title: Inspected SQLite schema for sessions and messages tables
description: Ran PRAGMA table_info against /home/davec/.hermes/state.db via heredoc Python script
resource: agentmemory://observation/obs_mxyktqjf_163195f58f14
tags: ["SQLite schema inspection", "PRAGMA table_info", "Hermes state database", "sessions table", "messages table", "commandrun"]
timestamp: 2026-12-22T10:44:16.923938+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A Python one-liner executed via terminal heredoc queried SQLite PRAGMA table_info for the sessions and messages tables in the Hermes state database to discover their column schemas. Both queries returned successfully (exit code 0) with no errors, revealing a sessions table with 56 columns and a messages table with 35 columns covering billing, compression, git metadata, tool calls, and message content fields. The command was auto-approved through a previously saved 'always' approval after being flagged for heredoc script execution.

## Facts
- Command executed: cd /home/davec/.hermes && python3 - <<'EOF' ... querying sqlite3 state.db
- Tool: terminal; exit_code: 0; duration_ms: 259; is_error: false; status: ok
- sessions table has 56 columns including: id, source, user_id, model, system_prompt, started_at, ended_at, message_count, tool_call_count, input_tokens, output_tokens, estimated_cost_usd, actual_cost_usd, title, archived, git_branch, chat_id, thread_id, project_id, compression-related fields, runtime_revision, prompt_cache_clock
- messages table has 35 columns including: id, session_id, role, content, tool_call_id, tool_calls, tool_name, timestamp, token_count, finish_reason, reasoning, codex_reasoning_items, compacted, _compressed_summary, message_uid, absorbed_message_uids, tool_call_uids
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' approval
- Working directory: /home/davec/.hermes

## Concepts
- SQLite schema inspection
- PRAGMA table_info
- Hermes state database
- sessions table
- messages table

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
