---
type: FileRead
title: Read prompt submission handler code
description: methods_prompt.py lines 520+ showing _lock_in_submit_turn and prompt.submit RPC handler
resource: agentmemory://observation/obs_mufcr7tc_3b43a0c700f0
tags: ["turn admission and history_lock", "prompt.submit RPC handler", "session state management", "input sanitization", "truncation validation", "fileread"]
timestamp: 2026-09-24T09:51:38.060618+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read a section of methods_prompt.py containing the _lock_in_submit_turn function that manages turn admission under history_lock, including truncation validation, session state mutation, and inflight turn startup. Also captured the beginning of the prompt.submit RPC handler which sanitizes input, handles interrupted speech, resolves sessions, and validates the _turn_author parameter. This reveals core turn lifecycle and client surface logic in the TUI gateway.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- _TRUNCATION_PARAMS tuple contains truncate_before_user_ordinal, truncate_before_row_id, truncate_before_message_id
- _lock_in_submit_turn runs under history_lock and returns (err, survivor_fields)
- Error 5035 returned when backend is retiring; error 4009 when subagent still running on lazy session; error 4004 for confirm_truncate without truncation params
- Session fields set during turn admission: running=True, _turn_cancel_requested=False, last_active=time.time(), _hosted_room_task
- _CLIENT_SURFACES frozenset contains "hud" and "voice-live" for session_notifications._surface_note
- prompt.submit RPC handler sanitizes text via hermes_cli.input_sanitize.sanitize_user_prompt_text
- display_kind is forced to "hidden" only when explicitly passed as "hidden"; otherwise None
- title_preview is truncated to 1000 chars in display_metadata
- _turn_author param must be a DeliveryAuthor instance from tools.bot_relay; dicts are rejected

## Concepts
- turn admission and history_lock
- prompt.submit RPC handler
- session state management
- input sanitization
- truncation validation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
