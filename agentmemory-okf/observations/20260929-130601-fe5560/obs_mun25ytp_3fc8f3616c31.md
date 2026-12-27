---
type: FileRead
title: methods_prompt.py submit flow (lines 577-634)
description: Core prompt submission handler: validation, session slot, transport rebind
resource: agentmemory://observation/obs_mun25ytp_3fc8f3616c31
tags: ["prompt submission flow", "session management", "hosted task", "voice-live context", "transport rebind", "DeliveryAuthor", "fileread"]
timestamp: 2026-09-29T19:17:19.880839+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

Read the middle of the prompt submission handler in methods_prompt.py. It shows the full pre-turn pipeline: stop-phrase shortcut, barge-in latch, session lookup, author validation (gateway-stamped only), hosted-task vs legacy fence error, active-session slot enforcement, client surface and voice-live context binding, skill-invocation replay expansion, compute-host isolation guard, and live-transport rebind before claiming the turn.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py, lines 577-634 (truncated at 634)
- Typed stop phrases handled via _typed_stop_phrase_response before session claim
- params["interrupted"] triggers mark_speech_interrupted() from tools.tts_streaming
- session, err = _sess_nowait(params, rid); returns err on failure
- raw_author must be a DeliveryAuthor instance or None; a dict is rejected with error 4124 ("turn author is stamped by the gateway, never by a client")
- hosted_task / hosted_terminal_callback set internal_hosted_submit; either _hosted_submit_error or _legacy_group_fence_error is invoked
- _ensure_active_session_slot enforces active session limit; refusal returns error 4090 with reason data
- session["client_surface"] set from params["surface"] if in _CLIENT_SURFACES else ""
- session["voice_live_context"] set to voice_context[:6000] only when client_surface == "voice-live" and voice_context is str, else ""
- Truncation params trigger _expand_skill_invocation_for_replay on text
- turn_isolation = _session_uses_compute_host(session, config); hosted room turns with isolation return error 4121
- Under _session_resume_lock: _reattach_refusal check, then _rebind_live_transport(sid, session, current_transport())

## Concepts
- prompt submission flow
- session management
- hosted task
- voice-live context
- transport rebind
- DeliveryAuthor

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 6 · Confidence: 1_
