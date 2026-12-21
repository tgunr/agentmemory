---
type: CommandRun
title: Local LLM chat completion test via curl
description: POST to localhost:8000/v1/chat/completions with qwen3-14b-tq4
resource: agentmemory://observation/obs_mtbewlee_d87395c77c58
tags: ["local LLM inference", "OpenAI API compatible endpoint", "Qwen3 reasoning model", "MLX", "curl HTTP POST", "max_tokens token limit", "commandrun"]
timestamp: 2026-08-27T11:01:01.137507+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

Tested a locally running OpenAI-compatible LLM server on port 8000 using curl. The qwen3-14b-tq4 model returned a completion that hit the 12-token max_tokens limit with finish_reason "length", and the response included a reasoning trace, indicating Qwen3-style reasoning output. The request completed successfully in about 3.2 seconds.

## Facts
- Sent POST request to http://127.0.0.1:8000/v1/chat/completions using curl
- Model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Request: role=user, content="say hi", max_tokens=12, temperature=0
- Response: finish_reason="length", completion_tokens=12, prompt_tokens=10, total_tokens=22
- Response included a "reasoning" field in the assistant message
- EXIT=0, real time 0m3.157s
- Output truncated by max_tokens limit before saying "hi"

## Concepts
- local LLM inference
- OpenAI API compatible endpoint
- Qwen3 reasoning model
- MLX
- curl HTTP POST
- max_tokens token limit

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 4 · Confidence: 1_
