---
type: CommandRun
title: Check turboquant model serving status on local ports
description: Ran diagnostic curl/ps/launchctl checks from /Users/davec
resource: agentmemory://observation/obs_mt9wwrwt_3971ec41f190
tags: ["local LLM model serving", "turboquant_mlx.serve", "MLX models", "port health check", "commandrun"]
timestamp: 2026-08-26T09:49:30.311571+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A diagnostic command checked which local ports are serving turboquant models, enumerated models on port 8000, listed running serve processes, and checked LaunchAgent status. Only port 8000 is active, serving three Qwen3.5/Qwen3 MLX models via a single turboquant_mlx.serve process. No LaunchAgents are configured.

## Facts
- Port 8000 returns HTTP 200; ports 8008 and 8080 are unreachable
- Three models served on port 8000: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- One turboquant_mlx.serve process running (PID 14869) on port 8000 with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4, prompt-concurrency 1, metal-cache-limit-gb 4
- No turboquant LaunchAgents registered via launchctl
- Command was flagged as HIGH by security scan (curl piped to python3) and auto-approved

## Concepts
- local LLM model serving
- turboquant_mlx.serve
- MLX models
- port health check

## Files
- `/Users/davec`

_Importance: 4 · Confidence: 1_
