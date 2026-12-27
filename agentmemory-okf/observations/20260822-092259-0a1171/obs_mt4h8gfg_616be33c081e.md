---
type: CommandRun
title: Nous Research API test fails with HTTP 403 without API key
description: Python urllib POST to inference API returned authentication required
resource: agentmemory://observation/obs_mt4h8gfg_616be33c081e
tags: ["API authentication", "HTTP 403 Forbidden", "inference API", "bearer token", "commandrun"]
timestamp: 2026-08-22T14:31:50.569212+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

A test script attempted to call the Nous Research inference API without an API key. The request to the /v1/chat/completions endpoint was rejected with HTTP 403 (error code 1010), confirming that authentication is required even for free models like tencent/hy3:free.

## Facts
- Executed Python code calling https://inference-api.nousresearch.com/v1/chat/completions
- Model requested: tencent/hy3:free
- No Authorization bearer token was included in request headers
- Response: HTTP 403 with error code 1010
- Script exited with code 0, captured 57 bytes of stdout

## Concepts
- API authentication
- HTTP 403 Forbidden
- inference API
- bearer token

_Importance: 4 · Confidence: 1_
