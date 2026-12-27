---
type: FileRead
title: Inspect methods_prompt.py imports and helper definitions
description: JSON-RPC prompt/attachment/respond handlers module
resource: agentmemory://observation/obs_mun1quje_2971b670110e
tags: ["JSON-RPC handler module", "method_ctx.bind_module", "HandlerRegistry", "context compressor", "user-originated turn view", "fileread"]
timestamp: 2026-09-29T19:05:34.482907+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read the top of methods_prompt.py to understand its module structure and helper functions. The file defines JSON-RPC prompt/attachment/respond handlers whose bodies are rebound onto server.py globals. Helper definitions for history user indices, message row ids, and memory/DB agreement checks are present, but _emit/_ok/_err and other turn-management helpers are not defined here (likely in server.py).

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Module docstring states bodies are rebound onto server.py globals at install time via method_ctx.bind_module
- Imports: contextlib, and from .method_ctx: HandlerRegistry, bind_module
- Defines _registry = HandlerRegistry(), method = _registry.method, _profile_scoped = _registry.profile_scoped
- Constants: _STALE_TARGET_MSG, _GROUP_PROBE_FAILED_MSG
- Helpers defined: _history_user_indices(history), _message_row_id(msg), _mem_db_pair_agrees(mem, db_msg)
- _history_user_indices returns indices of canonical live-user turns via user_originated_turn_view
- _message_row_id extracts durable SQLite row id from _row_id or row_id key
- _mem_db_pair_agrees compares live-memory entry to durable DB row by role, display-marker status, and sanitized user text
- Grep for _emit/_ok/_err/_persist_submit_user_row/_ensure_session_db_row/_start_inflight_turn/_clear_inflight_turn/_append_inflight_delta/_sess_nowait/_persist_branch_seed returned no matches in this file

## Concepts
- JSON-RPC handler module
- method_ctx.bind_module
- HandlerRegistry
- context compressor
- user-originated turn view

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
