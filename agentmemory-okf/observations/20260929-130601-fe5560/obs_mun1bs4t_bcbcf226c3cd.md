---
type: FileRead
title: Read prompt.submit RPC handler source
description: Lines 564-760 of methods_prompt.py via execute_code/sed
resource: agentmemory://observation/obs_mun1bs4t_bcbcf226c3cd
tags: ["RPC method handler", "prompt submission pipeline", "session management", "DeliveryAuthor validation", "voice context", "turn isolation", "prompt.submit", "fileread"]
timestamp: 2026-09-29T18:53:51.528085+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

Extracted the source of the prompt.submit RPC handler, revealing the full submission pipeline: input sanitization, hidden-kind whitelisting, title preview truncation, stop-phrase short-circuit, barge-in latching, DeliveryAuthor stamping to prevent client impersonation, hosted vs legacy submit fencing, session slot refusal before mutation, surface/voice context binding, truncation replay expansion, and hosted-turn isolation checks. This is the core gateway entry point for user prompt submission.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Handler is decorated with @method("prompt.submit") and takes (rid, params: dict) -> dict
- Sanitizes raw user text via hermes_cli.input_sanitize.sanitize_user_prompt_text
- Off-screen/widget intents use display_kind="hidden"; this RPC must not mint message kinds
- Title preview is truncated to 1000 chars and stored in display_metadata
- Stop phrases short-circuit via _typed_stop_phrase_response(rid, text)
- Client-side barge-in (interrupted) calls tools.tts_streaming.mark_speech_interrupted()
- _turn_author must be a DeliveryAuthor instance; client dicts are rejected with error 4124
- Hosted submit errors use _hosted_submit_error; legacy path uses _legacy_group_fence_error
- Session slot limit refusal (error 4090) happens before any session/DB mutation
- Session client_surface and voice_live_context (max 6000 chars) are set per submit
- Truncation/rewind replays via _expand_skill_invocation_for_replay
- Hosted room turns with isolated compute workers are rejected with error 4121

## Concepts
- RPC method handler
- prompt submission pipeline
- session management
- DeliveryAuthor validation
- voice context
- turn isolation
- prompt.submit

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 6 · Confidence: 1_
