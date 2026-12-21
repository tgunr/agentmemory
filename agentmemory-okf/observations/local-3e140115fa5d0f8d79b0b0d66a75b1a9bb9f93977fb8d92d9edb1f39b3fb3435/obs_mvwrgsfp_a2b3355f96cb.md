---
type: Search
title: Searched native token auth flow in dashboard_auth directory
description: Executed grep for native_token/NATIVE_TOKEN/mint/token_store patterns and listed dashboard_auth modules
resource: agentmemory://observation/obs_mvwrgsfp_a2b3355f96cb
tags: ["dashboard authentication", "native token flow", "PKCE authorization code", "WebSocket ticket minting", "audit events", "search"]
timestamp: 2026-10-31T18:55:13.137924+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

The agent probed the dashboard authentication codebase to understand the native token flow, locating the token endpoint, audit event names, and WebSocket ticket minting. This maps the relevant files for further work on native auth or token handling.

## Facts
- Found POST /auth/native/token endpoint defined in routes.py at line 595 as auth_native_token(request, body: _NativeTokenBody)
- Native token failure/success audit events are defined in audit.py lines 54-55 as NATIVE_TOKEN_FAILURE and NATIVE_TOKEN_SUCCESS
- Ticket minting function mint_ticket(*, user_id, provider, issuer="", ...) exists in ws_tickets.py at line 36
- dashboard_auth contains __init__.py, audit.py, base.py, body_limit.py, cookies.py, listener_client.py, login_page.py, middleware.py, native_flow.py, native_http.py, prefix.py, public_paths.py, refresh_singleflight.py, registry.py, request_utils.py, routes.py, token_auth.py, ws_tickets.py
- No token_store or _TOKEN_FILE matches were found in the grep results

## Concepts
- dashboard authentication
- native token flow
- PKCE authorization code
- WebSocket ticket minting
- audit events

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/routes.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/audit.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/ws_tickets.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth`

_Importance: 4 · Confidence: 1_
