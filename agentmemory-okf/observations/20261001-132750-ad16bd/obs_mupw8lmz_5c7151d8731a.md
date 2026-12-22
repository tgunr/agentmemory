---
type: CommandRun
title: Verify MLX LLM server health and generate test completion
description: Local endpoint 127.0.0.1:8000 with qwen3-8b-tq4 model
resource: agentmemory://observation/obs_mupw8lmz_5c7151d8731a
tags: ["MLX LLM server", "v1/chat/completions API", "qwen3-8b-tq4", "memory RSS monitoring", "local inference endpoint", "commandrun"]
timestamp: 2026-10-01T18:54:43.591320+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A shell loop polled the local MLX inference server until it responded on port 8000, then measured the server process memory and sent a test chat completion with the qwen3-8b-tq4 model. The request succeeded in under 2 seconds but terminated with finish_reason: length, indicating the 12-token max_tokens cap was reached. The command was security-flagged for unresolved nested shell execution but auto-approved.

## Facts
- Server at http://127.0.0.1:8000/v1/models became available after 3 seconds
- turboquant_mlx.serve process pid 86528 consuming 5.21 GB RSS memory
- POST /v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 returned HTTP 200 in 1.748s
- Response ID chatcmpl-2b465823-e289-433b-a426-87c735a04a08, finish_reason length (max_tokens 12 reached)
- Command exit code 0, no errors; output saved to /tmp/g1.json
- Security scan flagged command as HIGH risk for unresolved nested shell body; auto-approved by smart approval

## Concepts
- MLX LLM server
- v1/chat/completions API
- qwen3-8b-tq4
- memory RSS monitoring
- local inference endpoint

## Files
- `/tmp/g1.json`

_Importance: 5 · Confidence: 1_
