---
type: CommandRun
title: Probe local LLM server ports (8080, 8083, 8008) and test generation
description: Check which local inference servers are live and confirm model availability
resource: agentmemory://observation/obs_mt9ud3pc_2b6e429d8f91
tags: ["local LLM inference", "MLX server", "model endpoint probing", "Apple Silicon GPU", "commandrun"]
timestamp: 2026-08-26T08:38:13.242050+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 4
confidence: 1
---
# Summary

Probed three local inference endpoints to determine which model servers are currently running. Port 8080 serves three models including a 14B TurboQuant model and responded successfully to a chat completion request. Port 8083 is unreachable, meaning the 27B server is not currently running. Port 8008 hosts an 8B model and is live.

## Facts
- Port 8080 (MLX server) is live (HTTP 200) and serves three models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Port 8083 is down (HTTP 000) — the presumed 27B server is not running
- Port 8008 is live (HTTP 200) — the 8B model server is running
- Generation test on port 8080 with qwen3-14b-tq4 succeeded, returning a chat completion with reasoning content (finish_reason: length, max_tokens 40)
- Server reports system_fingerprint 0.31.3-0.32.0-macOS-27.0-arm64-arm-64bit-Mach-O-applegpu_g16g (Apple Silicon)

## Concepts
- local LLM inference
- MLX server
- model endpoint probing
- Apple Silicon GPU

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 4 · Confidence: 1_
