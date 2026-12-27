---
type: FileRead
title: Read prompt.submit RPC handler in methods_prompt.py
description: Lines 564-623 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun14jtu_8b02dcff04f8
tags: ["RPC handler", "input sanitization", "session management", "delivery author validation", "hosted tasks", "voice context", "fileread"]
timestamp: 2026-09-29T18:48:14.171858+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read the prompt.submit method handler, which is a complex RPC endpoint that validates and routes user prompt submissions. It enforces security boundaries by rejecting client-supplied turn authors, manages session slots and surfaces, handles voice live context, supports hosted task submissions, and integrates with stop-phrase detection and speech interruption. This matters because it is a central submission gate for the TUI gateway.

## Facts
- Method "@method("prompt.submit")" handles prompt submission RPC at lines 564-565
- Input text is sanitized via hermes_cli.input_sanitize.sanitize_user_prompt_text if it is a string
- display_kind is forced to "hidden" only when explicitly passed as "hidden"; otherwise None, preventing client-minted kinds
- title_preview is truncated to 1000 chars if present and non-empty
- _typed_stop_phrase_response is checked early and can short-circuit the handler
- params.get("interrupted") triggers tools.tts_streaming.mark_speech_interrupted() for client-side barge-in
- _turn_author must be a DeliveryAuthor instance from tools.bot_relay; raw dicts from clients are rejected with error 4124
- _hosted_task and _hosted_terminal_callback indicate internal hosted submit; mixed with isolated compute workers returns error 4121
- _ensure_active_session_slot can refuse with error 4090 before any session mutation
- session["client_surface"] is set from params["surface"] if valid, else cleared
- voice_live_context is stored only for "voice-live" surface, truncated to 6000 chars
- Truncation params trigger _expand_skill_invocation_for_replay on the text

## Concepts
- RPC handler
- input sanitization
- session management
- delivery author validation
- hosted tasks
- voice context

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
