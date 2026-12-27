---
type: FileRead
title: Read platform base.py session cleanup and background processing logic
description: Lines 4380-4434 of /Users/davec/.hermes/hermes-agent/gateway/platforms/base.py
resource: agentmemory://observation/obs_mufcqjsz_6bfcf2beafa7
tags: ["asyncio task management", "session cleanup", "background message processing", "late-arrival pending messages", "message event handling", "fileread"]
timestamp: 2026-09-24T09:51:06.940498+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read a section of gateway/platforms/base.py showing late-pending message re-queueing logic to prevent duplicate background tasks per session key, followed by the _process_message_background method that manages interrupt events, typing refresh, processing hooks, message handling, media delivery scoping, ephemeral reply unwrapping, stale response suppression, and response content extraction.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/platforms/base.py
- Handles late-arrival pending messages during session cleanup by re-queueing to _pending_messages to avoid concurrent _process_message_background tasks for the same session key (#17758 follow-up)
- _process_message_background(event, session_key) runs message processing as a background task
- Tracks delivery_attempted and delivery_succeeded via _record_delivery callback for processing-complete hook
- Uses interrupt_event from _active_sessions[session_key] or creates new asyncio.Event()
- Starts typing refresh via _start_typing_refresh before processing
- Runs on_processing_start hook, then _message_handler(event), within media delivery scope
- Suppresses stale response if interrupt_event is set and session has pending messages
- Unwraps EphemeralReply and extracts text_content/media_files via _extract_response_content

## Concepts
- asyncio task management
- session cleanup
- background message processing
- late-arrival pending messages
- message event handling

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/base.py`

_Importance: 3 · Confidence: 1_
