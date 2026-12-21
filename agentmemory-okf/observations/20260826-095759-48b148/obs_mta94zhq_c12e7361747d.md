---
type: CommandRun
title: Inference test against local TQ server :8000 returns empty body
description: curl POST to v1/chat/completions with qwen3-14b-tq4 model
resource: agentmemory://observation/obs_mta94zhq_c12e7361747d
tags: ["LLM inference API", "TurboQuant MLX", "OpenAI-compatible chat completions endpoint", "commandrun"]
timestamp: 2026-08-26T15:31:48.776713+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Executed an inference smoke test against a local TurboQuant/MLX server on port 8000 using the qwen3-14b-tq4 model via the OpenAI-compatible chat completions endpoint. The curl command exited successfully with code 0, but the response body was empty, indicating the server accepted the connection but returned no inference content.

## Facts
- Ran curl -s --max-time 60 POST to http://127.0.0.1:8000/v1/chat/completions
- Model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Request: user message "say hi in 3 words", max_tokens 20
- Exit code 0, no shell error
- Response body was empty between === headers (no JSON output returned)

## Concepts
- LLM inference API
- TurboQuant MLX
- OpenAI-compatible chat completions endpoint

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
