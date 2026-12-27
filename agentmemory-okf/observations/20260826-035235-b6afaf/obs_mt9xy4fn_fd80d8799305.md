---
type: CommandRun
title: Local LLM chat completion test via curl
description: POST to http://127.0.0.1:8000/v1/chat/completions using Qwen3-8B-tq4 MLX model
resource: agentmemory://observation/obs_mt9xy4fn_fd80d8799305
tags: ["LLM inference", "chat completions API", "MLX", "Qwen3 model", "local LLM serving", "commandrun"]
timestamp: 2026-08-26T10:18:32.816366+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A local LLM inference endpoint was tested using curl against the OpenAI-compatible chat completions API. The Qwen3-8B-tq4 model running via MLX on macOS returned a reasoning trace but was truncated at the 20-token max limit, confirming the endpoint is functional but the generation was cut short by token constraints.

## Facts
- Executed curl POST to localhost:8000/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Request sent user message "Say hello." with max_tokens=20 and temperature=0.0
- Response saved to /tmp/tq08-test.json; exit code 0
- Model returned finish_reason "length" with completion_tokens=20, hitting the max_tokens limit
- System fingerprint indicates macOS 27.0 arm64 with Apple GPU (applegpu_g16g)
- Usage: prompt_tokens=11 (10 cached), completion_tokens=20, total_tokens=31

## Concepts
- LLM inference
- chat completions API
- MLX
- Qwen3 model
- local LLM serving

## Files
- `/tmp/tq08-test.json`

_Importance: 5 · Confidence: 1_
