---
type: CommandRun
title: Checked turboquant serve on port 8000 and active models
description: Diagnostic curl/ps/log check against local MLX model server
resource: agentmemory://observation/obs_mt9xofux_2a2db32e3caf
tags: ["turboquant_mlx.serve", "MLX model server", "OpenAI-compatible /v1/models endpoint", "quantized model (qwen3-8b-tq4)", "Metal cache limit", "process inspection with ps", "commandrun"]
timestamp: 2026-08-26T10:11:01.061116+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A diagnostic check confirmed that the turboquant MLX server is running on 127.0.0.1:8000 and serving multiple models, including the qwen3-8b-tq4 quantized model used by the process. This establishes the current runtime state for subsequent development or testing work. The command also surfaced log file locations for debugging server behavior.

## Facts
- http://127.0.0.1:8000/v1/models responds successfully and lists three models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Active serve process is PID 46400: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Log files exist in /Users/davec/Library/Logs/: turboquant-14b-serve.log (942 bytes, Aug 26 04:23), turboquant-8b-serve.log (1554 bytes, Aug 26 05:11), turboquant-serve.err (54608 bytes, 04:24), turboquant-serve.log (53847 bytes, 04:24)
- The security scan flagged the curl | python3 pipe as HIGH risk (piping network output to an interpreter) but it was auto-approved by smart approval

## Concepts
- turboquant_mlx.serve
- MLX model server
- OpenAI-compatible /v1/models endpoint
- quantized model (qwen3-8b-tq4)
- Metal cache limit
- process inspection with ps

## Files
- `/Users/davec/Library/Logs/turboquant-14b-serve.log`
- `/Users/davec/Library/Logs/turboquant-8b-serve.log`
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 4 · Confidence: 1_
