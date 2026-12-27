---
type: FileRead
title: Read prompt.submit handler in methods_prompt.py
description: Inspecting lines 562-660 of the TUI gateway RPC handler for submit behavior
resource: agentmemory://observation/obs_mun2nrze_55dd0329339e
tags: ["RPC prompt.submit handler", "TTS barge-in interruption", "session slot limits", "hosted task submission", "compute host isolation", "voice-live transcript context", "skill invocation replay", "DeliveryAuthor gateway stamping", "fileread"]
timestamp: 2026-09-29T19:31:10.820060+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent inspected the prompt.submit RPC handler to understand gateway-side submission, authorization, and session behavior. Key details include delivery-author stamping by the relay, slot limit refusals, voice context handling, and transport rebinding. This informs any changes or diagnosis around prompt submission paths.

## Facts
- Handler is decorated with @method("prompt.submit") and lives in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py lines 562-660.
- Input text is passed through sanitize_user_prompt_text when it is a string; display_kind "hidden" is whitelisted for off-screen widget sends so no client bubble is rendered.
- title_preview is truncated to 1000 chars and stored in display_metadata when non-empty.
- Client-side barge-in calls mark_speech_interrupted from tools.tts_streaming and latches a note on the turn's model message.
- _turn_author must be a DeliveryAuthor from tools.bot_relay or the request is rejected with error 4124; client-supplied sender dicts are disallowed.
- Hosted vs legacy submission routing uses _hosted_submit_error and _legacy_group_fence_error; internal hosted submit with compute-host isolation returns error 4121.
- _ensure_active_session_slot refusal returns error 4090 with machine-readable reason and leaves the session untouched before busy queue, DB row, and agent build.
- session["client_surface"] is set from params surface when in _CLIENT_SURFACES, else empty string, rewritten on every submit.
- voice_context is capped at 6000 chars for voice-live surface and stored in session["voice_live_context"]; otherwise cleared.
- When truncation params are present and text is a string, _expand_skill_invocation_for_replay re-expands skill invocations so rewind replays transcript semantics.
- The handler rebinds the live transport via _rebind_live_transport so streaming stays on the active websocket after disconnect/fallback to stdio.
- The printed output was truncated after the transport rebinding comment, so the remainder of that block and any lines beyond 660 were not shown.

## Concepts
- RPC prompt.submit handler
- TTS barge-in interruption
- session slot limits
- hosted task submission
- compute host isolation
- voice-live transcript context
- skill invocation replay
- DeliveryAuthor gateway stamping

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
