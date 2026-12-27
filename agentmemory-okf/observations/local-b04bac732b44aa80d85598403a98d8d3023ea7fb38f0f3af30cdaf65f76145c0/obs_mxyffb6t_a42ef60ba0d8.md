---
type: CommandRun
title: POST to /api/status returns 405 Method Not Allowed
description: Endpoint only allows GET requests
resource: agentmemory://observation/obs_mxyffb6t_a42ef60ba0d8
tags: ["HTTP method restriction", "REST API status endpoint", "405 Method Not Allowed", "commandrun"]
timestamp: 2026-12-22T08:13:05.765136+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A diagnostic POST request to the local webapp status endpoint failed with 405 Method Not Allowed. The endpoint supports GET only, so any POST-based status check or action must be switched to GET or use a different endpoint.

## Facts
- curl POST to http://127.0.0.1:9120/api/status returned HTTP 405 Method Not Allowed
- Response Allow header specifies GET only
- Request included Authorization: Bearer token from ~/.hermes/webapp/session-token
- Server is uvicorn, CORS origin http://127.0.0.1:9120

## Concepts
- HTTP method restriction
- REST API status endpoint
- 405 Method Not Allowed

## Files
- `~/.hermes/webapp/session-token`

_Importance: 4 · Confidence: 1_
