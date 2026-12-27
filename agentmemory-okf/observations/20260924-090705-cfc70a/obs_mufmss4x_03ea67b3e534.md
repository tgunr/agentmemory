---
type: FileRead
title: Read methods_prompt.py JSON-RPC handlers
description: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mufmss4x_03ea67b3e534
tags: ["JSON-RPC handlers", "durable SQLite history", "context compression", "memory sync", "handler registry", "fileread"]
timestamp: 2026-09-24T14:32:47.213425+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 4
confidence: 1
---
# Summary

The agent read methods_prompt.py, which implements JSON-RPC handlers and helpers for matching live conversation memory against a durable SQLite transcript. The file reveals the durable-history loading path, row-id extraction, and memory/database agreement logic used for context truncation and replay safety.

## Facts
- File path: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Defines prompt/attachment/respond JSON-RPC handlers whose bodies are rebound onto server.py globals via method_ctx.bind_module at install time
- Uses HandlerRegistry from .method_ctx with method, profile_scoped decorators
- Constants: _STALE_TARGET_MSG, _GROUP_PROBE_FAILED_MSG
- Helper _message_row_id extracts durable SQLite row id from _row_id or row_id fields
- Helper _mem_db_pair_agrees validates live-memory vs durable DB message consistency (role, display_kind, sanitized user text)
- Helper _load_durable_truncation_history loads durable live-replay transcript via db.get_messages_as_conversation with include_row_ids=True
- Imports user_originated_turn_view from agent.context_compressor and sanitize_context from agent.memory_manager
- File content was truncated around line 86 during read

## Concepts
- JSON-RPC handlers
- durable SQLite history
- context compression
- memory sync
- handler registry

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
