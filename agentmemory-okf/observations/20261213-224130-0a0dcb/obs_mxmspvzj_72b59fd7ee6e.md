---
type: CommandRun
title: Kilo AI API smoke test via terminal
description: Verified chat/completions endpoint returns HTTP 200 with "ok" response
resource: agentmemory://observation/obs_mxmspvzj_72b59fd7ee6e
tags: ["API smoke test", "LLM gateway", "chat completions", "Kilo AI", "commandrun"]
timestamp: 2026-12-14T04:52:00.175724+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the Kilo AI API key from ~/.hermes/.env and called the chat/completions gateway. The request succeeded with HTTP 200, resolving kilo-auto/small to google/gemma-4-26b-a4b-it and returning assistant content "ok". This confirms API credentials and gateway connectivity are functional.

## Facts
- Tool: terminal, task_id: 20261213_224130_0a0dcb, status: ok, duration: 864ms
- Loaded KILO_API_KEY from ~/.hermes/.env; key length 311, prefix eyJh
- POST to https://api.kilo.ai/api/gateway/v1/chat/completions with model kilo-auto/small returned HTTP 200
- Response: model google/gemma-4-26b-a4b-it, content "ok", usage 15 prompt + 2 completion tokens
- Raw response saved to /tmp/_k.json

## Concepts
- API smoke test
- LLM gateway
- chat completions
- Kilo AI

## Files
- `~/.hermes/.env`
- `/tmp/_k.json`

_Importance: 5 · Confidence: 1_
