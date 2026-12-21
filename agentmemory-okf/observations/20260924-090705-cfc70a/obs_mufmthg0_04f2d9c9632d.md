---
type: FileRead
title: Read prompt.submit RPC handler in methods_prompt.py
description: Lines 564-623+ of ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mufmthg0_04f2d9c9632d
tags: ["RPC method handler", "prompt submission", "input sanitization", "session management", "turn author validation", "hosted tasks", "voice context", "error codes 4090, 4121, 4124", "fileread"]
timestamp: 2026-09-24T14:33:20.011625+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Read the prompt.submit RPC handler implementation, which validates and processes user prompt submissions including input sanitization, stop phrase detection, turn author gating, hosted task handling, session slot limits, surface binding, voice context, and skill invocation replay expansion. The handler enforces server-side stamping of turn authors and refuses client-claimed authors with error 4124.

## Facts
- File path: ~/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Method decorated with @method("prompt.submit"), function signature _(rid, params: dict) -> dict
- Sanitizes raw_text via hermes_cli.input_sanitize.sanitize_user_prompt_text
- display_kind whitelisted to "hidden" for off-screen/widget intents; RPC must not mint kinds
- title_preview truncated to 1000 chars in display_metadata
- Checks _typed_stop_phrase_response(rid, text) and returns early if matched
- Client barge-in handled via tools.tts_streaming.mark_speech_interrupted() when params.interrupted
- _turn_author must be DeliveryAuthor; client dicts rejected with error 4124
- Hosted submit vs legacy group fence error branching; error 4121 if hosted room turns use isolated compute workers
- Session slot limit refusal returns error 4090 before busy queue/db row/agent build
- voice_live_context capped at 6000 chars, only applied when client_surface == "voice-live"
- Truncation params trigger _expand_skill_invocation_for_replay for text re-expansion
- Content truncated at line 623 after "# Re-bind to the current transpo"

## Concepts
- RPC method handler
- prompt submission
- input sanitization
- session management
- turn author validation
- hosted tasks
- voice context
- error codes 4090, 4121, 4124

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
