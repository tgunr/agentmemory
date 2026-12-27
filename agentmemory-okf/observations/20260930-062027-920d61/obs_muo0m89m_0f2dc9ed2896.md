---
type: Error
title: MCP OAuth 'canva' failing in non-interactive gateway
description: Repeated authorization failures in gateway.error.log
resource: agentmemory://observation/obs_muo0m89m_0f2dc9ed2896
tags: ["MCP OAuth", "non-interactive environment", "token refresh failure", "OAuthNonInteractiveError", "error"]
timestamp: 2026-09-30T11:21:45.559045+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 6
confidence: 1
---
# Summary

The gateway.error.log shows repeated MCP OAuth failures for the 'canva' server because the background gateway has no interactive session and no cached tokens. A token refresh returned HTTP 400, and the OAuth flow raises OAuthNonInteractiveError, blocking browser-based authorization. Resolution requires interactive login via `hermes mcp login canva` followed by a gateway restart/reload.

## Facts
- MCP OAuth setup failed repeatedly for server 'canva' in non-interactive/background context
- Error: non-interactive environment and no cached tokens found; run `hermes mcp login canva` interactively first
- Token refresh failed with HTTP 400
- OAuth flow error traceback originates in tools/mcp_oauth.py _redirect_handler and _raise_if_non_interactive raising OAuthNonInteractiveError
- Recommended fix: run `hermes mcp login canva` interactively to (re)authorize, then restart or reload the gateway

## Concepts
- MCP OAuth
- non-interactive environment
- token refresh failure
- OAuthNonInteractiveError

## Files
- `~/.hermes/logs/gateway.error.log`
- `tools/mcp_oauth.py`
- `tools/mcp_oauth_provider.py`

_Importance: 6 · Confidence: 1_
