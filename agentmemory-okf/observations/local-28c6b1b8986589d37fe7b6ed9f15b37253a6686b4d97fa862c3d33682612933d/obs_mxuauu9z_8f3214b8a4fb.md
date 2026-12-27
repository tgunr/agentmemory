---
type: CommandRun
title: Found _handle_create_session implementation in api_server.py
description: grep located session creation handler at line 2517 in Hermes agent gateway
resource: agentmemory://observation/obs_mxuauu9z_8f3214b8a4fb
tags: ["async web request handler", "session creation API", "off-loop write concurrency pattern", "session ID validation", "commandrun"]
timestamp: 2026-12-19T10:54:07.559222+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A terminal grep searched api_server.py for the _handle_create_session method and returned its full implementation. The handler creates session rows via POST /api/sessions, performs bot chat peer creation, validates session IDs for safety and length, and checks runtime locks before proceeding. This establishes the session creation entry point and validation logic in the Hermes API server.

## Facts
- Function `async def _handle_create_session(self, request: web.Request) -> web.Response` defined at line 2517 of gateway/platforms/api_server.py
- Handler for POST /api/sessions that creates an empty Hermes session row
- Uses off-loop write pattern so concurrent same-id creates cannot both return 201
- Calls create_peer_bot_chat from gateway.platforms.api_server_bot_chat for bot chat ownership (#139370)
- Validates session ID: rejects control chars (\r\n\x00), path-unsafe IDs, empty IDs, and IDs over _MAX_SESSION_HEADER_LEN
- Extracts system_prompt, source, and runtime_request from request body; checks _runtime_lock_error
- Command executed in ~/.hermes/hermes-agent/ with exit code 0

## Concepts
- async web request handler
- session creation API
- off-loop write concurrency pattern
- session ID validation

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 3 · Confidence: 1_
