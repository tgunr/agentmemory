---
type: CommandRun
title: Session key header references found in API server
description: grep for session-key/session_key in gateway/platforms/api_server.py
resource: agentmemory://observation/obs_mxvulme8_f89ebf24e2a7
tags: ["X-Hermes-Session-Key header", "per-channel memory scope", "gateway session key routing", "commandrun"]
timestamp: 2026-12-20T12:54:35.935169+00:00
source: agentmemory
session_id: local-37d5aff47d19ec008369397d3dff8f43141ca070fd72afddd6e244789bc8676e
importance: 5
confidence: 1
---
# Summary

Searched for session-key/session_key usage in the Hermes API server to understand how the X-Hermes-Session-Key header is handled. The header is used for per-channel memory scope, validated against API_SERVER_KEY authentication, and used to resolve live sessions via the routing store. This reveals the session management pattern in the gateway platform.

## Facts
- Header name: X-Hermes-Session-Key, defined at line 58 as session_key_header
- Key functions: _declared_conversation_session (line 1569), _parse_session_key_header (line 1622)
- Session key validation checks authentication with API_SERVER_KEY before accepting the header (line 1632)
- Session key used for per-channel memory scope routing via store.routing.latest_session_for_peer (line 1584)
- 15 matching lines found across lines 58-1632 in gateway/platforms/api_server.py

## Concepts
- X-Hermes-Session-Key header
- per-channel memory scope
- gateway session key routing

## Files
- `gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
