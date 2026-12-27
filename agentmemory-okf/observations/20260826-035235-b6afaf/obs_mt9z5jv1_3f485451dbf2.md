---
type: CommandRun
title: Verified MLX model server on localhost:8000
description: Checked /v1/models endpoint and listed available models
resource: agentmemory://observation/obs_mt9z5jv1_3f485451dbf2
tags: ["local model serving", "MLX", "API health check", "commandrun"]
timestamp: 2026-08-26T10:52:19.019110+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Confirmed a local MLX model inference server is running on port 8000 and responding to the /v1/models endpoint. Three models are served, including two Qwen3.5 variants from mlx-community and a local turboquant quantized qwen3-8b model. The curl-to-python pipe triggered a security scan warning but was auto-approved.

## Facts
- Server on port 8000 returned HTTP 200 for /v1/models
- Three models available: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Command used curl piped to python3 for JSON parsing, flagged as HIGH security risk but auto-approved

## Concepts
- local model serving
- MLX
- API health check

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 4 · Confidence: 1_
