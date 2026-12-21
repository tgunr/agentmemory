---
type: CommandRun
title: MLX Qwen3-14B-tq4 inference test via localhost:8000
description: Verified local model server responds to chat/completions, but output truncated at max_tokens=8
resource: agentmemory://observation/obs_mta97vsi_e227b302b38d
tags: ["MLX model serving", "LLM inference API", "chat completions", "token limit truncation", "turboquant", "commandrun"]
timestamp: 2026-08-26T15:34:03.950140+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A shell script waited for the local MLX model server on port 8000, then sent a real chat completion request. The server responded with HTTP 200 in under 3 seconds, confirming the endpoint is functional. However, the generation hit the max_tokens=8 limit before producing "pong", so the test verified connectivity but not the exact output behavior.

## Facts
- Port 8000 became available after ~2 seconds of polling
- POST /v1/chat/completions returned HTTP 200 in 2.67 seconds
- Model used: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Request asked model to "reply with exactly: pong" with max_tokens=8
- Response finish_reason was "length"; reasoning content truncated ("Okay, the user wants me") — did not output "pong"
- Token usage: 13 prompt + 8 completion = 21 total tokens
- Server log at /Users/davec/Library/Logs/turboquant-14b-serve.log showed successful prior POST and GET /v1/models calls

## Concepts
- MLX model serving
- LLM inference API
- chat completions
- token limit truncation
- turboquant

## Files
- `/Users/davec/Library/Logs/turboquant-14b-serve.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
