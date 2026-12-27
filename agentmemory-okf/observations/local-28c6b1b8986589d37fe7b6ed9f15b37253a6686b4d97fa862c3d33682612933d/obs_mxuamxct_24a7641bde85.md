---
type: Search
title: Grep for auth handling in Hermes gateway API server
description: Search of api_server.py and api_server_openai_routes.py for 401/403, Bearer, and authorization logic
resource: agentmemory://observation/obs_mxuamxct_24a7641bde85
tags: ["API authentication", "Bearer token validation", "HTTP 401/403 error handling", "fail-closed authorization adapter", "API_SERVER_KEY", "Hermes gateway", "search"]
timestamp: 2026-12-19T10:47:58.301400+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

A grep was run across the Hermes gateway platform API server files to locate authentication and authorization behavior. The results map out multiple 401/403 paths, Bearer token validation, and a fail-closed authorization adapter tied to specific issue numbers, which helps diagnose auth-related errors in the gateway.

## Facts
- api_server.py:621 and :625 return HTTP 403 responses.
- api_server.py:766 documents that a handler should return its auth check's 401 instead of running the handler.
- api_server.py:910 notes the cause chain RuntimeError -> AuthError disambiguates failures, tied to issue #89401.
- api_server.py:1381 sets status=401; :1384 validates the Bearer token and returns None when OK, otherwise 401, with a no-key branch in connect().
- api_server.py:1399 logs "API server rejected invalid API key".
- api_server.py:1420-1425 implements a fail-closed _authorization_adapter resolver for default bot credentials (issue #84266), calling runner._authorization_adapter(platform, _api_request_profile.get()).
- api_server.py:1448 returns 401 with code invalid_platform_event_authorization for invalid platform event authorization.
- api_server.py:1634 rejects X-Hermes-Session-Key with 403 unless API key authentication (API_SERVER_KEY) is present.
- api_server.py:2219 documents GET /health/detailed as Bearer-authenticated.
- api_server.py:3349-3361 extracts the token from "Bearer " headers and returns 401 "invalid fire token" when invalid.
- api_server_openai_routes.py:879 returns 403 with "Configure API_SERVER_KEY to enable this feature."
- api_server_openai_routes.py:970-976 notes the header is 403-gated on API_SERVER_KEY so a wake self-post can authenticate, and that the check is presentation-only relative to ordinary API-key/session authorization.

## Concepts
- API authentication
- Bearer token validation
- HTTP 401/403 error handling
- fail-closed authorization adapter
- API_SERVER_KEY
- Hermes gateway

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`
- `~/.hermes/hermes-agent/gateway/platforms/api_server_openai_routes.py`

_Importance: 3 · Confidence: 1_
