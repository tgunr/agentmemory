---
type: CommandRun
title: Inspected _handle_session_chat in api_server.py
description: Terminal command grepped for chat patterns and printed lines 2948-3000 of gateway/platforms/api_server.py
resource: agentmemory://observation/obs_mxuaqj28_e2a57100784e
tags: ["session chat API", "agent turn execution", "transient failure retry", "AuthorityRefusal handling", "hermes.session.chat.completion", "commandrun"]
timestamp: 2026-12-19T10:50:46.400963+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

An inspection command was run to locate chat-related code and read the _handle_session_chat method in gateway/platforms/api_server.py. The output reveals the synchronous session chat endpoint that executes one agent turn, applies concurrency limiting, supports a single transient-failure re-run, handles AuthorityRefusal, and returns a hermes.session.chat.completion JSON response. This matters for understanding how session-based agent turns are orchestrated and retried.

## Facts
- Tool: terminal; command searched apps/desktop/src and apps/docs/content/en for "hermes://chat", "'chat' ==", or "kind === 'chat'" then printed sed lines 2948-3000 of gateway/platforms/api_server.py
- grep portion returned no matches; only the ===SESSIONCHAT=== section appeared
- _handle_session_chat handles POST /api/sessions/{session_id}/chat — one synchronous agent turn plus one bounded re-run of a transient failure
- The turn runs through _run_agent and counts toward the concurrency/cap (#7483)
- Transient re-run logic references #93091 item 5 and #115325; resumes the failed attempt's unanswered tail row from a fresh store read; auth/quota/config/model never re-run
- Handles AuthorityRefusal (e.g., chat-platform-owned session /v1/runs 409, not 500) via store_error_response
- Returns web.json_response with object "hermes.session.chat.completion", session_id, assistant message, usage, and runtime

## Concepts
- session chat API
- agent turn execution
- transient failure retry
- AuthorityRefusal handling
- hermes.session.chat.completion

## Files
- `gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
