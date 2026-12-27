---
type: CommandRun
title: MLX chat completion test hit max_tokens before answering
description: Local qwen3-8b-tq4 endpoint at localhost:8000
resource: agentmemory://observation/obs_mt9vlb8o_1599ffef2d6a
tags: ["MLX local inference server", "Qwen3 reasoning model with reasoning field", "max_tokens truncation / finish_reason length", "OpenAI-compatible chat completions API", "commandrun"]
timestamp: 2026-08-26T09:12:35.874818+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A curl request to the local MLX-based Qwen3-8B TurboQuant server was sent asking for a single-word reply ("pong") with max_tokens=30. The model returned finish_reason "length" with no content and a 126-character reasoning trace, indicating it exhausted its token budget on reasoning before producing the final answer. This confirms the model emits reasoning tokens and that max_tokens constrains the total completion length.

## Facts
- Endpoint: http://127.0.0.1:8000/v1/chat/completions
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Request: user asked for just the word "pong", max_tokens=30, temperature=0
- Response finish_reason: "length" — token limit reached before completing answer
- Message content is None; reasoning field present with length 126 characters
- Usage: prompt_tokens=15, completion_tokens=30, total_tokens=45, cached_tokens=14
- Raw output saved to /tmp/tq08_gen_raw.json

## Concepts
- MLX local inference server
- Qwen3 reasoning model with reasoning field
- max_tokens truncation / finish_reason length
- OpenAI-compatible chat completions API

## Files
- `/tmp/tq08_gen_raw.json`

_Importance: 5 · Confidence: 1_
