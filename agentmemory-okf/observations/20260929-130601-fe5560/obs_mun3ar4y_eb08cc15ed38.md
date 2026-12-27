---
type: FileRead
title: Read session submit logic in methods_prompt.py
description: Lines 572-630 of tui_gateway/methods_prompt.py
resource: agentmemory://observation/obs_mun3ar4y_eb08cc15ed38
tags: ["session management", "transport rebinding", "voice context", "DeliveryAuthor", "hosted submit", "turn isolation", "fileread"]
timestamp: 2026-09-29T19:49:02.816102+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a section of methods_prompt.py implementing turn submission validation and session state mutation. The code guards client-supplied authorship via DeliveryAuthor, enforces hosted versus legacy submit modes, checks session capacity before DB writes, rebinds client surface and voice context per turn, expands skill invocations for replay, blocks hosted turns on isolated compute workers, and rebinds the live transport under a session resume lock.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- display_kind set to "hidden" only when params explicitly requests it
- title_preview truncated to 1000 chars for display_metadata
- Interrupted turns call mark_speech_interrupted() from tools.tts_streaming
- _turn_author must be a DeliveryAuthor instance; client dicts rejected with error 4124
- internal_hosted_submit true when _hosted_task or _hosted_terminal_callback present
- Session slot limit refusal returns error 4090 before touching DB or building agent
- client_surface rebound to params["surface"] if in _CLIENT_SURFACES, else empty string
- voice_live_context capped at 6000 chars only for voice-live surface
- Truncation params trigger _expand_skill_invocation_for_replay on text
- Hosted room turns with isolated compute workers rejected with error 4121
- Transport rebind occurs under _session_resume_lock to avoid orphan reap issues (#116464)

## Concepts
- session management
- transport rebinding
- voice context
- DeliveryAuthor
- hosted submit
- turn isolation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 4 · Confidence: 1_
