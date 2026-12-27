---
type: CommandRun
title: Local Qwen3 LLM inference test via curl
description: POST to localhost:8000/v1/chat/completions, model replied "pong"
resource: agentmemory://observation/obs_mt9w1wto_6b3ea9876863
tags: ["local LLM inference", "OpenAI-compatible API", "Qwen3 reasoning model", "MLX quantization", "cURL chat completion", "commandrun"]
timestamp: 2026-08-26T09:25:30.345985+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A locally hosted Qwen3-8B quantized model was tested through a curl POST to the OpenAI-compatible chat completions endpoint on localhost:8000. The model was asked to reply with only "pong" and returned "\n\npong" with finish_reason "stop", after 483 characters of hidden reasoning and 117 completion tokens. This confirms the local MLX-based inference server is operational and responding correctly.

## Facts
- Endpoint: http://127.0.0.1:8000/v1/chat/completions (OpenAI-compatible chat API)
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- User prompt: "Reply with the word pong, nothing else."
- Response content: "\n\npong", finish_reason: stop
- Reasoning length: 483 characters
- Token usage: prompt_tokens=17, completion_tokens=117 (max_tokens=800, temperature=0)
- Response saved to /tmp/tq08_done.json; exit code 0

## Concepts
- local LLM inference
- OpenAI-compatible API
- Qwen3 reasoning model
- MLX quantization
- cURL chat completion

## Files
- `/tmp/tq08_done.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 4 · Confidence: 1_
