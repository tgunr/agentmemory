---
type: CommandRun
title: Checked local model server /v1/models endpoint
description: Query to localhost:8000/v1/models returned a successful model list
resource: agentmemory://observation/obs_mtamab2y_feeeeffa03d5
tags: ["MLX", "OpenAI-compatible /v1/models listing", "local inference server", "TurboQuant quantized model", "commandrun"]
timestamp: 2026-08-26T21:39:52.088477+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 3
confidence: 1
---
# Summary

The agent verified that a local model inference server on port 8000 is up and exposing an OpenAI-compatible /v1/models route, listing three MLX-backed models including a local TurboQuant qwen3-8b checkpoint. This confirms the runtime environment has available models ready for inference.

## Facts
- Endpoint http://localhost:8000/v1/models responded with exit code 0 and returned a JSON list of 3 models.
- Model IDs listed: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.
- All three model entries share created timestamp 1787780391.
- Command was flagged by security scan: MEDIUM schemeless URL in sink context and HIGH pipe to interpreter (curl | python3); it was auto-approved by smart approval.

## Concepts
- MLX
- OpenAI-compatible /v1/models listing
- local inference server
- TurboQuant quantized model

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 3 · Confidence: 1_
