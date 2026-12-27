---
type: FileRead
title: Read methods_prompt.py session turn logic (lines 488-542)
description: tui_gateway/methods_prompt.py, offset 488, limit 55 of 1274 lines
resource: agentmemory://observation/obs_muok7p2d_66fb233b2ccd
tags: ["session turn management", "deferred agent initialization", "history_lock concurrency", "truncation parameters", "terminal error frames with retained snapshots", "fileread"]
timestamp: 2026-09-30T20:30:19.809162+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read lines 488-542 of methods_prompt.py, exposing the deferred-agent turn submission flow (_run_after_agent_ready) and the locked turn admission/submission function (_lock_in_submit_turn). The code manages session concurrency via history_lock, applies truncation cuts, handles cancels and init failures with retained error snapshots, and guards against watch-child races in lazy sessions.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py, 1274 total lines, 66390 bytes
- _run_after_agent_ready waits for a deferred agent build via _wait_agent_for_prompt, then submits the prompt or emits a terminal turn error with retained snapshot on failure
- Init failure emits _emit_terminal_turn_error with error_surface layer=runtime, code=agent_init_failed, retryable=True; sets session running=False and last_active under history_lock
- Cancel path checks _turn_cancel_requested and session.running, emits an error event so the turn does not vanish silently after {status: streaming}
- _TRUNCATION_PARAMS = ("truncate_before_user_ordinal", "truncate_before_row_id", "truncate_before_message_id")
- _lock_in_submit_turn runs under history_lock via _session_turn_admission, rejects non-admitted sessions with error 5035 (backend is retiring), handles watch-child races for lazy sessions
- References issue #63078 regarding slow builds not eating accepted in-flight messages

## Concepts
- session turn management
- deferred agent initialization
- history_lock concurrency
- truncation parameters
- terminal error frames with retained snapshots

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
