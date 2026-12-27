---
type: CommandRun
title: Inspect web_server session token and auth gate code
description: Read web_server.py lines 280-340 and web_server_session_token.py
resource: agentmemory://observation/obs_mxyfd0nx_44875cffa246
tags: ["session token authentication", "loopback session token", "dashboard auth gate", "commandrun"]
timestamp: 2026-12-22T08:11:18.813456+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the dashboard auth/session-token implementation. It revealed the loopback session token validation, public API allowlist import, query-token download path, and how the session token value is sourced.

## Facts
- _DASHBOARD_EMBEDDED_CHAT_ENABLED is a module-level True constant shared by WS endpoints and SPA token injection
- ChatFileUploadLimitMiddleware is added before FastAPI can spool multipart attachments
- PUBLIC_API_PATHS is imported from hermes_cli.dashboard_auth.public_paths as _PUBLIC_API_PATHS
- _has_valid_session_token checks the _SESSION_HEADER_NAME header first, then legacy Authorization: Bearer
- Both paths validate via matches_loopback_session_token from hermes_cli.web_server_boundary
- _QUERY_TOKEN_API_PATHS contains only /api/files/download for ?token= downloads
- _has_valid_query_token redeems file tickets via _file_tickets.redeem or validates query token for allowed paths
- Session token source: HERMES_DASHBOARD_SESSION_TOKEN env, file:<path>, or freshly minted per process start

## Concepts
- session token authentication
- loopback session token
- dashboard auth gate

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_server_session_token.py`

_Importance: 4 · Confidence: 1_
