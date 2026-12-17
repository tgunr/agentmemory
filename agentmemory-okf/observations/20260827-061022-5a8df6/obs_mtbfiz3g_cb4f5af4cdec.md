---
type: CommandRun
title: Test API endpoints with timeouts
description: Testing /v1/completions and /v1/chat/completions connectivity
resource: agentmemory://observation/obs_mtbfiz3g_cb4f5af4cdec
tags: ["API timeout", "LLM inference latency", "OpenAI compatible API", "streaming completions", "commandrun"]
timestamp: 2026-08-27T11:18:25.290742+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 5
confidence: 1
---
# Summary

The user attempted to test the local inference server's responsiveness using two different API endpoints. Both requests failed to return valid HTTP responses within the specified timeout windows, indicating the server is either unresponsive or the model loading/inference is taking too long.

## Facts
- The /v1/completions endpoint timed out after 40 seconds (HTTP 000).
- The chat streaming test was interrupted/cut short by the 10s cap and head command.
- The target model is /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.

## Concepts
- API timeout
- LLM inference latency
- OpenAI compatible API
- streaming completions

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
