---
type: FileRead
title: _parse_session_key_header method in api_server.py
description: Security validation of X-Hermes-Session-Key header
resource: agentmemory://observation/obs_mxub5947_d87cadba679f
tags: ["session key validation", "header injection prevention", "API key authentication", "fileread"]
timestamp: 2026-12-19T11:02:13.351362+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 6
confidence: 1
---
# Summary

Inspected the _parse_session_key_header method which guards the per-channel memory scope header. It enforces API-key-only authentication, blocks header injection via control characters, and caps header length.

## Facts
- Method located at line 1622 in ~/.hermes/hermes-agent/gateway/platforms/api_server.py
- Validates X-Hermes-Session-Key header, returning (key_or_None, None) or (None, error)
- Requires API key authentication (API_SERVER_KEY); narrower credentials like RoomLink HermesRoom grants cannot set scope
- Rejects control characters via regex [\r\n\x00] to prevent header injection
- Enforces max length via _MAX_SESSION_HEADER_LEN
- Uses secrets_match to compare bearer token against _expected_api_key()

## Concepts
- session key validation
- header injection prevention
- API key authentication

## Files
- `~/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 6 · Confidence: 1_
