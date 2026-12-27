---
type: CommandRun
title: Verify turboquant MLX model server status and processes
description: Localhost:8000 /v1/models queried; multiple serve instances detected
resource: agentmemory://observation/obs_mt9vju6s_51043aace183
tags: ["HTTP API model listing", "MLX model serving", "turboquant_mlx.serve", "process monitoring", "commandrun"]
timestamp: 2026-08-26T09:11:27.121577+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Diagnostic command confirmed the local OpenAI-compatible model endpoint at port 8000 is healthy (HTTP 200) and enumerated three available models. Process inspection found two turboquant_mlx.serve instances serving the same local qwen3-8b-tq4 model on ports 8000 and 8008, plus an SSH session to a remote machine that forwarded this check.

## Facts
- HTTP 200 returned from http://127.0.0.1:8000/v1/models
- Three models listed: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- PID 60261 runs turboquant_mlx.serve for qwen3-8b-tq4 on port 8000
- PID 66925 runs turboquant_mlx.serve for qwen3-8b-tq4 on port 8008
- PID 61709 is an SSH tunnel to davec@192.168.88.7 relaying the command via hermes-agent
- Command was flagged HIGH for piping curl into python3 and auto-approved

## Concepts
- HTTP API model listing
- MLX model serving
- turboquant_mlx.serve
- process monitoring

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/tmp/hermes-snap-ed4541bbb8f0.sh`

_Importance: 4 · Confidence: 1_
