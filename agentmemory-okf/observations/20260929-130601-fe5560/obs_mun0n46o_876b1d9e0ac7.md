---
type: FileRead
title: Read session persist and agent-ready turn logic in methods_prompt.py
description: Lines 447-512 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun0n46o_876b1d9e0ac7
tags: ["session persistence", "error handling", "agent initialization wait", "terminal turn error", "turn thread", "fileread"]
timestamp: 2026-09-29T18:34:40.744228+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the persist-and-submit path and the post-agent-ready turn thread from methods_prompt.py. The code shows how message submission lazily creates session DB rows, handles storage errors with distinct error codes, and releases session slots on failure; the turn thread waits for a slow build to complete without losing the accepted message, then emits a terminal error with a retained snapshot if agent init fails.

## Facts
- _persist_session_row_for_submit lazily persists the DB row when a user sends a message; issue #111868 requires a resumable transcript even if the first build freezes
- Storage failures use describe_storage_failure from hermes_state_user_copy; error codes are 5072 (storage unavailable), 5070 (disk full), 5071 (other write failure)
- On persist failure the session slot is released: running=False, last_active updated, _hosted_room_task popped, _clear_inflight_turn and _release_active_session_slot called
- _run_after_agent_ready is the turn thread body that waits for a deferred build via _wait_agent_for_prompt (issue #63078) before running
- Agent initialization failure emits a terminal turn error with error_surface layer=runtime, code=agent_init_failed, retryable=True, retaining a snapshot for disconnected clients

## Concepts
- session persistence
- error handling
- agent initialization wait
- terminal turn error
- turn thread

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
