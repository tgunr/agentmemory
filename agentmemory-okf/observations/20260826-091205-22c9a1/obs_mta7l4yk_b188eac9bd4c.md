---
type: CommandRun
title: Check live served models and gateway errors
description: Verified models on :8000 and inspected gateway error log for model init issues
resource: agentmemory://observation/obs_mta7l4yk_b188eac9bd4c
tags: ["API gateway model serving", "context window validation", "MLX model deployment", "gateway error log monitoring", "commandrun"]
timestamp: 2026-08-26T14:48:23.128800+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic command to list models served on localhost:8000 and tail the Hermes gateway error log. Confirmed three MLX models are live, found recurring bluebubbles server connection errors, and identified a context window validation error for qwen3:1.7b (40K tokens vs 64K minimum). The curl-to-python3 pipe triggered a security approval prompt which the user granted.

## Facts
- Three models served live on :8000: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Gateway error log shows repeated bluebubbles connection failures to http://localhost:1234
- Context-length rejection found: qwen3:1.7b context window 40,960 tokens below Hermes Agent minimum 64,000
- Command required user approval due to HIGH security scan on curl | python3 pipe to interpreter

## Concepts
- API gateway model serving
- context window validation
- MLX model deployment
- gateway error log monitoring

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 5 · Confidence: 1_
