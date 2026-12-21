---
type: CommandRun
title: Live 14B generation and health check via local API
description: curl POST to localhost:8000 /v1/chat/completions with qwen3-14b-tq4
resource: agentmemory://observation/obs_mtbdhzm6_4ebba287afad
tags: ["local MLX inference server", "OpenAI-compatible chat completions API", "Qwen3 14B quantized model", "turboquant-mlx", "TQ4 quantization", "health endpoint check", "finish_reason length", "commandrun"]
timestamp: 2026-08-27T10:21:40.105553+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A live smoke test exercised a local 14B Qwen3 quantized model through an OpenAI-compatible chat completions endpoint. Generation stopped at the 12-token limit with only reasoning output, while the health check succeeded, confirming the server was reachable and responding.

## Facts
- Test sent a chat completion request to http://127.0.0.1:8000/v1/chat/completions using model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- Prompt asked the model to say hi in 3 words with max_tokens 12 and temperature 0; the request used 14 prompt tokens and 12 completion tokens for 26 total.
- Response finish_reason was length, and the assistant message contained only reasoning text: Okay, the user asked me to say hi.
- Cached tokens were 0, and the server health endpoint returned status ok with both curl commands exiting 0.

## Concepts
- local MLX inference server
- OpenAI-compatible chat completions API
- Qwen3 14B quantized model
- turboquant-mlx
- TQ4 quantization
- health endpoint check
- finish_reason length

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
