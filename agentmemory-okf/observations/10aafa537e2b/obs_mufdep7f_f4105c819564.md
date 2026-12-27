---
type: FileRead
title: Read gateway platform base.py _process_message_background method
description: Lines 4390-4439 of 4707 in base.py
resource: agentmemory://observation/obs_mufdep7f_f4105c819564
tags: ["gateway platform base class", "message processing pipeline", "interrupt handling", "ephemeral reply", "TTS synthesis", "fileread"]
timestamp: 2026-09-24T10:09:53.686537+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read a slice of the gateway platform base class showing the _process_message_background coroutine. This method orchestrates message processing: typing refresh, processing hooks, handler invocation, diagnostic-wake muting, ephemeral reply handling, stale-response suppression on interrupt, content extraction, and optional TTS synthesis. It is part of the session task lifecycle in the gateway platform abstraction.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/platforms/base.py (4707 lines total)
- Method: _process_message_background(self, event, session_key) — background task that processes a message
- Reuses interrupt event handle_message() installed; creates new Event only if removed externally
- Starts typing refresh task, runs on_processing_start hook, calls self._message_handler(event)
- Diagnostic wake messages are muted: response set to None under _media_delivery_scope
- EphemeralReply unwrapped via _unwrap_ephemeral; TTL applies after send
- Suppresses stale response if interrupt_event is set and session has pending messages
- Extracts text_content and media_files via _extract_response_content
- Conditionally synthesizes auto TTS via _wants_auto_tts / _synthesize_auto_tts

## Concepts
- gateway platform base class
- message processing pipeline
- interrupt handling
- ephemeral reply
- TTS synthesis

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/base.py`

_Importance: 3 · Confidence: 1_
