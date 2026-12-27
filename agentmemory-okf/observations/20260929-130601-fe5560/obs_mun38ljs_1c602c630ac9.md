---
type: FileRead
title: Read methods_prompt.py session persistence and turn logic
description: Lines 432-500 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun38ljs_1c602c630ac9
tags: ["session persistence", "storage error handling", "turn thread deferred build", "error code 5070 5071 5072", "fileread"]
timestamp: 2026-09-29T19:47:22.259938+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a slice of methods_prompt.py showing session persistence logic: rebind ID mapping, structured storage error data, the submit persistence flow with three distinct error codes, and the turn thread that waits for a slow agent build before executing. This reveals how the system survives storage failures and deferred builds without losing the user's message.

## Facts
- Code section covers rebind row ID mapping, session history truncation, and history version increment (lines 432-438)
- _storage_error_data(failure, raw) returns machine-readable error dict with code, cause, and details via storage_failure_details(raw) (lines 441-444)
- _persist_session_row_for_submit(rid, session, text, display_kind) lazily persists DB row on user message; handles storage failure with error codes 5072 (unavailable), 5070 (disk full), 5071 (other) and releases active session slot on failure (lines 447-487)
- _run_after_agent_ready(...) is turn thread body that waits for deferred agent build via _wait_agent_for_prompt before running; references issue #63078 (lines 490-500)

## Concepts
- session persistence
- storage error handling
- turn thread deferred build
- error code 5070 5071 5072

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
