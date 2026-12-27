---
type: FileRead
title: Read dashboard_auth/middleware.py session token and peek_session logic
description: Lines 200-260: session token header verification and public-route session peek
resource: agentmemory://observation/obs_mxyff4vi_d660c894b786
tags: ["dashboard auth middleware", "session token header", "peek_session", "provider registry", "fileread"]
timestamp: 2026-12-22T08:12:57.582850+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

Inspected the middleware's session-token header handling and peek_session implementation. The session token header path is gated to the "session-token" provider only and requires access_token_works_alone. peek_session provides side-effect-free session verification for public routes across bearer, cookie, and header transports.

## Facts
- File: /home/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/middleware.py
- Read offset 200, limit 180; output truncated around line 258
- _SESSION_TOKEN_HEADER = "x-hermes-session-token", provider key "session-token"
- _session_token_header_session verifies only the registered session-token provider via constant-time check
- peek_session returns verified Session for public paths without side effects (no refresh, cookie writes, audit, or 401)
- peek_session handles bearer, cookie, and session-token-header paths; returns None on ProviderError

## Concepts
- dashboard auth middleware
- session token header
- peek_session
- provider registry

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/middleware.py`

_Importance: 3 · Confidence: 1_
