---
type: CommandRun
title: Gateway model list and TQ4 chat completion smoke test
description: Local MLX gateway responds successfully on both endpoints
resource: agentmemory://observation/obs_mtbdkui9_5b91ae098bd4
tags: ["local MLX gateway", "chat completions", "model listing", "commandrun"]
timestamp: 2026-08-27T10:23:53.453271+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The local gateway is serving the expected model catalog, including the TurboQuant TQ4 model. A chat completion request to that model succeeded and returned a valid completion response, confirming end-to-end availability.

## Facts
- GET http://127.0.0.1:8000/v1/models returned 3 models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- POST http://127.0.0.1:8000/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 returned a chat.completion object with id chatcmpl-fe210dea-bde1-440c-afea-28e45af3749f
- The curl command completed with exit code 0

## Concepts
- local MLX gateway
- chat completions
- model listing

_Importance: 4 · Confidence: 1_
