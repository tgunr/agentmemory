---
type: CommandRun
title: Binary search found max 56 tools accepted by chat/completions API
description: Tested localhost:8001/v1/chat/completions with truncated tool lists
resource: agentmemory://observation/obs_mujtneu0_0ce75e78617c
tags: ["API request size limits", "tool count limit", "binary search", "HTTP 400 error", "chat completions API", "commandrun"]
timestamp: 2026-09-27T12:55:38.708801+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A Python script bisected the number of tools in a saved chat request to find the server's acceptance limit. It determined that up to 56 tools are accepted, and confirmed that 56 tools combined with the full system message still succeeds. This helps characterize request size constraints on the local v1/chat/completions endpoint.

## Facts
- Binary search over tool count (range 50-100) determined maximum working tool count is 56
- With 56 tools and the full system message, the request returns OK (not 400)
- Request dump source: /tmp/kilo-req-dump.json
- Target endpoint: http://localhost:8001/v1/chat/completions
- Script detected 400 HTTP errors as the failure signal for oversized requests

## Concepts
- API request size limits
- tool count limit
- binary search
- HTTP 400 error
- chat completions API

## Files
- `/tmp/kilo-req-dump.json`

_Importance: 5 · Confidence: 1_
