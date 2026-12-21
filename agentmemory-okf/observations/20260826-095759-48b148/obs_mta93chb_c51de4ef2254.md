---
type: CommandRun
title: TQ server and service status verification
description: Diagnostic curl/ps/launchctl check of TurboQuant MLX stack
resource: agentmemory://observation/obs_mta93chb_c51de4ef2254
tags: ["TurboQuant MLX", "LLM inference server health check", "process monitoring", "ollama termination", "hermes gateway", "commandrun"]
timestamp: 2026-08-26T15:30:32.292292+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command confirmed the TurboQuant MLX inference server is healthy on port 8000 serving three models, ollama was successfully terminated, and both the TQ serve process and hermes gateway are active. This verifies the expected service state after tq14 operations.

## Facts
- TQ API on 127.0.0.1:8000 responded with 3 models: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, and local path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- ollama process is not running (killed by tq14 as expected)
- turboquant_mlx serve process running as PID 47994 with command: python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1
- hermes gateway running as PID 48543 with launchctl label ai.hermes.gateway
- pgrep -f 'tui_gateway.entry' returned PIDs: 4174, 31753, 41641, 66365, 90341
- All commands completed with exit_code=0 and no errors

## Concepts
- TurboQuant MLX
- LLM inference server health check
- process monitoring
- ollama termination
- hermes gateway

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
