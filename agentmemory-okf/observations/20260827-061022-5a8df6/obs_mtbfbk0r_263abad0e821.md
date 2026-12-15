---
type: CommandRun
title: Check local LLM server models and health
description: Querying local API endpoints for available models and status
resource: agentmemory://observation/obs_mtbfbk0r_263abad0e821
tags: ["local LLM server", "MLX models", "health check", "API endpoint", "commandrun"]
timestamp: 2026-08-27T11:12:37.991903+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 3
confidence: 1
---
# Summary

The agent executed curl commands to verify the local model server's availability and list active models. This confirms the inference engine is running and identifies the specific Qwen3.5 MLX models available for use.

## Facts
- Server is running at http://127.0.0.1:8000
- Available models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Health status is "ok"

## Concepts
- local LLM server
- MLX models
- health check
- API endpoint

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 3 · Confidence: 1_
