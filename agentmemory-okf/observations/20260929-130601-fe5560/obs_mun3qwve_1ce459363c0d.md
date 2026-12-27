---
type: CommandRun
title: Read prompt.submit method body (lines 560-700)
description: execute_code inspected tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun3qwve_1ce459363c0d
tags: ["RPC method handler", "session management", "input sanitization", "voice-live context", "DeliveryAuthor", "commandrun"]
timestamp: 2026-09-29T20:01:36.741502+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A shell command printed lines 560-700 of methods_prompt.py, revealing the full prompt.submit RPC body. The method handles session resolution, author validation, hosted task gating, session slot limits, surface binding, voice context injection, skill invocation replay expansion, and compute host isolation checks before delegating to the relay handler.

## Facts
- The @method("prompt.submit") handler lives in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py around line 560.
- Client surfaces carrying model-bound notes are frozenset({"hud", "voice-live"}) via session_notifications._surface_note.
- Input text is sanitized via hermes_cli.input_sanitize.sanitize_user_prompt_text before processing.
- Clients cannot set _turn_author unless it is a DeliveryAuthor; error 4124 is returned otherwise.
- Active session slot limits are checked early with error 4090 before the session, db row, or agent build is touched.
- voice_context (max 6000 chars) is stored only when client_surface is "voice-live"; otherwise cleared.
- title_preview is truncated to 1000 chars in display_metadata.
- Hosted room turns with isolated compute workers return error 4121.
- Typed stop phrases short-circuit via _typed_stop_phrase_response.

## Concepts
- RPC method handler
- session management
- input sanitization
- voice-live context
- DeliveryAuthor

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
