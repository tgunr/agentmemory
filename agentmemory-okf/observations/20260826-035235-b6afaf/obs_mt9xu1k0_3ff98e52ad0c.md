---
type: CommandRun
title: Test 14B TurboQuant model on local inference server
description: Verified qwen3-14b-tq4 startup via tq_switch.sh and probed the :8000 OpenAI-compatible API
resource: agentmemory://observation/obs_mt9xu1k0_3ff98e52ad0c
tags: ["TurboQuant MLX quantized inference", "safetensors sharding", "OpenAI-compatible chat completions API", "local model server on port 8000", "commandrun"]
timestamp: 2026-08-26T10:15:22.449318+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The 14B TurboQuant MLX model loaded successfully and registered on the local server at port 8000 alongside two 4-bit MLX models. However, the follow-up generation test printed no response text, indicating the chat completion may have failed or returned empty output. This suggests the 14B inference path needs separate verification.

## Facts
- Model directory /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 contains two safetensors shards: model-00001-of-00002.safetensors (5,329,299,492 bytes) and model-00002-of-00002.safetensors (3,663,559,133 bytes), plus model.safetensors.index.json (110,353 bytes).
- Starting with bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14 printed "TurboQuant 14 up on :8000" and bound the 14B model to port 8000.
- GET http://127.0.0.1:8000/v1/models returned mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- A chat completion request (model qwen3-14b-tq4, max_tokens 20, temperature 0.0, prompt "Say hello in one sentence.") produced no RESP output, so generation response was empty or failed despite exit code 0.
- Command was flagged HIGH by security scan for piping curl output into python3 twice, auto-approved by smart approval; suggested safer alternatives were tirith run or vet.

## Concepts
- TurboQuant MLX quantized inference
- safetensors sharding
- OpenAI-compatible chat completions API
- local model server on port 8000

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model-00001-of-00002.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model-00002-of-00002.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4/model.safetensors.index.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
