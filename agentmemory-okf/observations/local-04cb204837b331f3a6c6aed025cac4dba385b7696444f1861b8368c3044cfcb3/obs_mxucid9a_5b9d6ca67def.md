---
type: discovery
title: Located X-Hermes-Session-Key validation in api_server.py
description: Searching gateway/platforms for session key header parsing and concurrency-limited responses
resource: agentmemory://observation/obs_mxucid9a_5b9d6ca67def
tags: ["session key header validation", "API key authentication", "header injection prevention", "per-channel memory scope", "Responses API state store", "concurrency limiting", "discovery"]
timestamp: 2026-12-19T11:40:24.862605+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The agent inspected the Hermes gateway platform code to understand how the X-Hermes-Session-Key header is authenticated and validated. This matters because the header selects a memory or scope and must not be usable with narrower credentials, so the implementation enforces API key auth and header hygiene.

## Facts
- Found _parse_session_key_header defined at /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py:1622
- Method validates the X-Hermes-Session-Key header and returns (key_or_None, None) on success or (None, error) on failure
- Requires the caller to present the API key (API_SERVER_KEY via bearer token); unauthenticated requests get HTTP 403
- Rejects control characters CR, LF, and NUL in the header to prevent header injection on the echo path
- Enforces a maximum header length using self._MAX_SESSION_HEADER_LEN
- Docstring notes a narrower credential such as a RoomLink HermesRoom grant on /v1/runs must not be used to pick a session scope
- Also located a Responses state section with _current_response_store returning a ResponseStore for the routed profile home
- Search for _concurrency_limited_response in api_server_*.py output was truncated

## Concepts
- session key header validation
- API key authentication
- header injection prevention
- per-channel memory scope
- Responses API state store
- concurrency limiting

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
