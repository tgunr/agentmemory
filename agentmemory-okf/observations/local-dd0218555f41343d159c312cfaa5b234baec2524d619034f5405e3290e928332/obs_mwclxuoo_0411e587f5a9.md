---
type: CommandRun
title: Kilo AI gateway API test via curl
description: POST to chat/completions returned HTTP 200 from Nvidia Nemotron model
resource: agentmemory://observation/obs_mwclxuoo_0411e587f5a9
tags: ["API testing", "curl HTTP request", "LLM chat completion", "Kilo AI gateway", "token limit truncation", "Bearer token authentication", "commandrun"]
timestamp: 2026-11-11T21:04:50.321568+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

A terminal command tested the Kilo AI gateway API by sending a simple "say ok" prompt to the kilo-auto/free model. The request authenticated with a Bearer token loaded from ~/.hermes/.env and returned HTTP 200, but the assistant message content was null with finish_reason "length", indicating the 16 max_tokens limit prevented actual content generation. The full response was written to /tmp/kilo_test.json.

## Facts
- Executed curl POST to https://api.kilo.ai/api/gateway/v1/chat/completions
- Loaded environment including KILOCODE_API_KEY from ~/.hermes/.env before request
- Requested model kilo-auto/free; response routed to nvidia/nemotron-3.5-super-vl:free by provider Nvidia
- HTTP status code: 200; exit code: 0; cwd: /Users/davec
- Request sent message "say ok" with max_tokens: 16
- Response body saved to /tmp/kilo_test.json; message content null, finish_reason: length, suggesting token limit truncation

## Concepts
- API testing
- curl HTTP request
- LLM chat completion
- Kilo AI gateway
- token limit truncation
- Bearer token authentication

## Files
- `/tmp/kilo_test.json`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
