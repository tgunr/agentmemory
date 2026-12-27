---
type: FileRead
title: Read methods_prompt.py lines 432-499 (persist + run-after-agent-ready)
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun1okq4_3b50f2ce74a0
tags: ["session persistence", "storage failure handling", "deferred build wait", "inflight turn management", "fileread"]
timestamp: 2026-09-29T19:03:48.423890+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a slice of methods_prompt.py covering session history row rebinding, storage error formatting, lazy session-row persistence on submit (with disk-full and generic failure handling plus slot release), and the start of the turn-thread runner that waits for a deferred build.

## Facts
- Lines 432-438: row-id rebind logic maps old active row IDs to new IDs and sets dropped ones to None, increments session history_version.
- Lines 441-444: _storage_error_data returns machine-readable error data (code, cause, details) for storage failures.
- Lines 447-487: _persist_session_row_for_submit lazily persists DB row on user submit; on failure returns storage error (5072/5070/5071), releases session slot, clears inflight turn.
- Lines 490+: _run_after_agent_ready is turn-thread body that waits for deferred build then runs agent.

## Concepts
- session persistence
- storage failure handling
- deferred build wait
- inflight turn management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
