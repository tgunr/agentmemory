---
type: CommandRun
title: Gateway restart API call returned 401 session expired
description: POST /api/gateway/restart on 127.0.0.1:9120
resource: agentmemory://observation/obs_mxyffkli_08f602f6d7ec
tags: ["session authentication", "gateway restart", "401 unauthorized", "commandrun"]
timestamp: 2026-12-22T08:13:17.958824+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A gateway restart was attempted via the local webapp API using a bearer token from ~/.hermes/webapp/session-token, but the server rejected it as an expired/invalid session. The token likely needs refreshing (re-login) before the restart endpoint can be invoked.

## Facts
- Command read session token from ~/.hermes/webapp/session-token and POSTed to http://127.0.0.1:9120/api/gateway/restart
- Response: HTTP/1.1 401 Unauthorized, error session_expired, reason invalid_or_expired_session
- curl exit code 0 (request completed but HTTP auth failed)
- Server: uvicorn on port 9120 with CORS origin http://127.0.0.1:9120

## Concepts
- session authentication
- gateway restart
- 401 unauthorized

## Files
- `~/.hermes/webapp/session-token`

_Importance: 4 · Confidence: 1_
