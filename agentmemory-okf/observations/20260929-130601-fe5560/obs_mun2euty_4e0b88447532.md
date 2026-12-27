---
type: FileRead
title: Read TUI prompt.submit handler in methods_prompt.py
description: Inspected lines 560 onward of the TUI gateway prompt submission handler; output truncated mid-handler.
resource: agentmemory://observation/obs_mun2euty_4e0b88447532
tags: ["TUI gateway", "prompt.submit RPC", "input sanitization", "client surfaces", "TTS barge-in", "DeliveryAuthor trust boundary", "hosted task submission", "session slot limits", "fileread"]
timestamp: 2026-09-29T19:24:14.594540+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

This read inspects the TUI gateway prompt.submit handler, focusing on input sanitization, hidden off-screen sends, turn authorship, hosted submissions, session slot limits, and per-turn client and voice context. It shows trust boundaries around DeliveryAuthor and prompt.submit plus stateful session fields rewritten each turn. The output was truncated before the remainder of the handler.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py from offset 560 with limit 120; output was truncated near line 621 inside the prompt.submit handler.
- Defines _CLIENT_SURFACES as a frozenset containing hud and voice-live; these are per-turn client surfaces that carry a model-bound note via session_notifications._surface_note.
- Implements the prompt.submit RPC handler; it sanitizes text with hermes_cli.input_sanitize.sanitize_user_prompt_text and supports hidden display_kind for off-screen widget sends so no client renders a bubble and the RPC does not mint new message kinds.
- title_preview is capped at 1000 chars in display_metadata when it is a non-empty string, and _typed_stop_phrase_response is checked before session setup.
- Interrupted prompts call tools.tts_streaming.mark_speech_interrupted for client-side barge-in and latch the turn so the model message carries the note.
- DeliveryAuthor must come from tools.bot_relay; a dict _turn_author supplied by a client is rejected with RPC error 4124 because the gateway stamps the turn author.
- Hosted task or terminal callback params set internal_hosted_submit and use _hosted_submit_error, otherwise _legacy_group_fence_error is used; _ensure_active_session_slot refuses before the busy queue, db row, or agent build and returns 4090 with an optional machine-readable reason.
- Every submit rewrites session client_surface to the params surface only when it is hud or voice-live, otherwise empty, to avoid stale surface state.
- Voice live context stores up to 6000 chars of voice_context only for voice-live and otherwise clears voice_live_context; it is model input only while the persisted user row keeps the spoken words.
- Truncation params trigger _expand_skill_invocation_for_replay for text and session key, including rewind replay of skill invocations or short /work sends; turn_isolation comes from _session_uses_compute_host with dashboard process isolation config.

## Concepts
- TUI gateway
- prompt.submit RPC
- input sanitization
- client surfaces
- TTS barge-in
- DeliveryAuthor trust boundary
- hosted task submission
- session slot limits
- voice live context
- skill invocation replay
- process isolation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
