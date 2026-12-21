---
type: CommandRun
title: Listed models on local server at port 8001
description: Queried /v1/models endpoint of a local OpenAI-compatible server
resource: agentmemory://observation/obs_mufo5kvb_ef90d82811c7
tags: ["OpenAI-compatible API", "local inference server", "/v1/models endpoint", "curl", "commandrun"]
timestamp: 2026-09-24T15:10:43.937291+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

The agent probed a local OpenAI-compatible inference server on localhost:8001 to enumerate available models. The server returned exactly one model, "system", owned by Apple, confirming the endpoint is reachable and exposing a single model.

## Facts
- Command: curl -s http://localhost:8001/v1/models 2>/dev/null | head -20
- Exit code 0; server responded successfully
- Response object type "list" with a single entry
- Model id is "system", owned_by "Apple", created 1790262643

## Concepts
- OpenAI-compatible API
- local inference server
- /v1/models endpoint
- curl

_Importance: 2 · Confidence: 1_
