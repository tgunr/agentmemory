---
type: CommandRun
title: Read sections of methods_prompt.py via execute_code
description: Inspected tui_gateway/methods_prompt.py imports/binding and handler lines 432-560
resource: agentmemory://observation/obs_mun3qfvk_bffbb4a6ff39
tags: ["JSON-RPC handlers", "HandlerRegistry / method_ctx.bind_module", "Session history truncation and row-id rebinding", "存储失败处理", "commandrun"]
timestamp: 2026-09-29T20:01:14.716807+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet to print the head and lines 432-560 of methods_prompt.py, revealing JSON-RPC handler structure for prompt/attachment/respond operations, session history truncation with row-id rebinding, and storage failure reporting paths used by the GUI/toast layer.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Module docstring: Prompt / attachment / respond JSON-RPC handlers; bodies rebound onto server.py globals at install time via method_ctx.bind_module
- Imports HandlerRegistry, bind_module from .method_ctx; defines _registry = HandlerRegistry() with method and profile_scoped decorators
- Helper functions seen: _history_user_indices, _message_row_id, _mem_db_pair_agrees
- Lines 432-560 include session history truncation/rebinding logic, _storage_error_data, and _persist_session_row_for_submit
- References agent.context_compressor.user_originated_turn_view, agent.memory_manager.sanitize_context, hermes_state_user_copy storage helpers

## Concepts
- JSON-RPC handlers
- HandlerRegistry / method_ctx.bind_module
- Session history truncation and row-id rebinding
- 存储失败处理

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
