---
type: CommandRun
title: Start TurboQuant 8B model on port 8000
description: Stopped all serves, launched qwen3-8b-tq4 via tq_switch.sh, verified serving and process
resource: agentmemory://observation/obs_mt9xxwwy_81a91b29c5eb
tags: ["TurboQuant MLX LLM serving", "MLX model inference", "curl pipe to python security risk", "commandrun"]
timestamp: 2026-08-26T10:18:23.068296+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Stopped all TurboQuant serves and confirmed none were running, then started the 8B Qwen3 model via tq_switch.sh 8. Verified the service is listening on port 8000 with the expected model loaded, ran a chat completion test (returned empty), and confirmed the serve process is active as PID 13452. A security scan flagged the curl-to-python pipe as HIGH but the command was auto-approved.

## Facts
- Stopped all TurboQuant serves; no serves running afterward
- Started 8B model: bash tq_switch.sh 8 → TurboQuant 8 up on :8000
- Model path: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Models on :8000: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Generation test "Say hello." returned empty content
- Running process PID 13452: python -m turboquant_mlx.serve --model ...qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Exit code 0; security scan flagged HIGH for curl | python3 pipe to interpreter, auto-approved

## Concepts
- TurboQuant MLX LLM serving
- MLX model inference
- curl pipe to python security risk

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
