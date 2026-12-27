---
type: CommandRun
title: Local MLX model server verification
description: Listed models and ran chat completion against qwen3-8b-tq4
resource: agentmemory://observation/obs_mt9vnarp_c6617af1b2f0
tags: ["local LLM inference", "MLX model server", "chat completions API", "Qwen3", "commandrun"]
timestamp: 2026-08-26T09:14:08.578506+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Verified that a local MLX model server is running and serving the qwen3-8b-tq4 model. The model list confirmed the target model is available, and a chat completion test successfully returned "pong" with a stop finish reason and 519 chars of reasoning, indicating the model loaded and generated correctly.

## Facts
- Server at http://127.0.0.1:8000/v1/models lists 3 models, including /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Generation test used model qwen3-8b-tq4, max_tokens 400, temperature 0, prompt "Reply with exactly one word: pong."
- Response: finish_reason "stop", content "\n\npong", reasoning length 519 characters
- Exit code 0; raw response saved to /tmp/tq08_final.json
- Command was flagged by security scan (HIGH: pipe curl to python3) but auto-approved

## Concepts
- local LLM inference
- MLX model server
- chat completions API
- Qwen3

## Files
- `/tmp/tq08_final.json`

_Importance: 4 · Confidence: 1_
