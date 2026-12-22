---
type: CommandRun
title: Gateway restart attempt returns HTTP 401 Unauthorized
description: POST http://127.0.0.1:9120/api/gateway/restart rejected: no_cookie
resource: agentmemory://observation/obs_mxyf9egq_e673178a00ec
tags: ["HTTP 401 Unauthorized", "API gateway restart", "authentication cookie", "uvicorn", "commandrun"]
timestamp: 2026-12-22T08:08:30.074534+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

The agent issued a POST request to restart a local gateway at port 9120, but the server responded with HTTP 401 Unauthorized because no authentication cookie was provided. The uvicorn server directed the client to /login for authentication. Although the curl command exited successfully, the gateway restart was not performed due to missing credentials.

## Facts
- Command: curl -s -m 5 -i -X POST http://127.0.0.1:9120/api/gateway/restart
- Response: HTTP/1.1 401 Unauthorized from uvicorn server
- Error body: {"error":"unauthenticated","detail":"Unauthorized","reason":"no_cookie","login_url":"/login"}
- Command exit code: 0, duration: 316ms, tool status: ok
- Task ID: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0

## Concepts
- HTTP 401 Unauthorized
- API gateway restart
- authentication cookie
- uvicorn

_Importance: 4 · Confidence: 1_
