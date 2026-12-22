---
type: CommandRun
title: Tested local Qwen3 8B chat endpoint with 7*8 query
description: Curl to http://127.0.0.1:8008/v1/chat/completions using turboquant-mlx-work model
resource: agentmemory://observation/obs_mt956spn_ff9b5dd379cc
tags: ["OpenAI-compatible chat completions API", "local MLX inference server", "quantized model", "token limit truncation", "commandrun"]
timestamp: 2026-08-25T20:53:28.664657+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

A local inference endpoint was tested with a simple arithmetic prompt to check response behavior. The model hit the token limit while generating reasoning and the captured output was cut to 800 bytes, so the final answer was not visible.

## Facts
- Command queried an OpenAI-compatible chat completions endpoint at http://127.0.0.1:8008/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.
- Prompt asked for only the number for 7 * 8, with temperature 0 and max_tokens 200.
- Response had finish_reason length and partial assistant reasoning containing arithmetic confusion before output was truncated by head -c 800; no final answer was visible.
- Tool exit code was 0; stdout was raw JSON piped through head -c 800.

## Concepts
- OpenAI-compatible chat completions API
- local MLX inference server
- quantized model
- token limit truncation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 3 · Confidence: 1_
