---
type: FileRead
title: Reading prompt.submit handler in methods_prompt.py
description: Lines 575-604 of 1286 in TUI gateway methods
resource: agentmemory://observation/obs_muoki4v0_90699f02eef4
tags: ["RPC method handler", "input sanitization", "session management", "barge-in / speech interruption", "TUI gateway", "fileread"]
timestamp: 2026-09-30T20:38:26.841156+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read lines 575-604 of methods_prompt.py, revealing the prompt.submit RPC handler that sanitizes user input, enforces hidden-only display_kind, truncates title_preview, handles stop phrases and barge-in interruptions, and resolves the session before importing DeliveryAuthor. The file is 1286 lines total and this segment covers the entry point of prompt submission logic in the TUI gateway.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Total lines: 1286, file size: 66977 bytes; read offset 575 limit 30, truncated with hint to continue at offset 605
- _CLIENT_SURFACES = frozenset({"hud", "voice-live"}) for per-turn client surfaces carrying session_notifications._surface_note
- @method("prompt.submit") RPC handler defined; sanitizes text via hermes_cli.input_sanitize.sanitize_user_prompt_text
- display_kind whitelisted to "hidden" only; otherwise None — RPC must not mint kinds
- title_preview truncated to 1000 characters if non-empty string; stored in display_metadata
- _typed_stop_phrase_response(rid, text) checked for stop phrases; returns early if matched
- params.get("interrupted") triggers mark_speech_interrupted() from tools.tts_streaming for client-side barge-in
- Session retrieved via _sess_nowait(params, rid); error returned if session lookup fails
- DeliveryAuthor imported from tools.bot_relay within the handler

## Concepts
- RPC method handler
- input sanitization
- session management
- barge-in / speech interruption
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
