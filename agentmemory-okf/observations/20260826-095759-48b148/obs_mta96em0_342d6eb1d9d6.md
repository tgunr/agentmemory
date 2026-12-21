---
type: CommandRun
title: TQ serve model generation test times out
description: curl to localhost:8000/v1/chat/completions timed out after 40s
resource: agentmemory://observation/obs_mta96em0_342d6eb1d9d6
tags: ["mlx_lm.server", "LLM inference", "HTTP timeout", "TurboQuant serve", "Qwen3-14B", "model generation hang", "commandrun"]
timestamp: 2026-08-26T15:32:55.024524+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

The TurboQuant MLX serve server is running and previously handled a chat completion successfully, but a follow-up generation test timed out after 40 seconds with no response bytes, suggesting the model may be hanging during generation or the request is blocked.

## Facts
- TurboQuant-MLX serve running on 127.0.0.1:8000 with mlx_lm.server backend
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Earlier POST /v1/chat/completions returned HTTP 200 at 05:15:16; prompt processing completed 14/14 tokens
- New curl request timed out after 40006ms with 0 bytes received; curl_exit=28
- Metal buffer-cache limit: 4.00 GiB explicit
- Serve log at /Users/davec/Library/Logs/turboquant-14b-serve.log

## Concepts
- mlx_lm.server
- LLM inference
- HTTP timeout
- TurboQuant serve
- Qwen3-14B
- model generation hang

## Files
- `/Users/davec/Library/Logs/turboquant-14b-serve.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
