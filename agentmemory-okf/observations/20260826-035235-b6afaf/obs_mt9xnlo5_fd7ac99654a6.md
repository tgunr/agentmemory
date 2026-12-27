---
type: CommandRun
title: Stop and restart TurboQuant 8B serve (tq08) on port 8000
description: Verified tq_switch.sh stop then tq08.sh start cycle
resource: agentmemory://observation/obs_mt9xnlo5_fd7ac99654a6
tags: ["TurboQuant MLX serve", "tq_switch.sh", "model serving restart", "commandrun"]
timestamp: 2026-08-26T10:10:21.934712+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Stopped the running TurboQuant serve via tq_switch.sh, confirmed port 8000 went down, then started tq08.sh which brought the 8B model back up on port 8000. The chat completions test returned no printable content, so generation success is unconfirmed from this run.

## Facts
- Before stop, port 8000 served 3 models: mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Running process: turboquant_mlx.serve for qwen3-8b-tq4 on 127.0.0.1:8000 with --prompt-concurrency 1 --metal-cache-limit-gb 4
- tq_switch.sh stop reported "All TurboQuant serves stopped"
- Port 8000 returned HTTP 000 after stop (down as expected)
- tq08.sh start reported "TurboQuant 8B up on :8000 (/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4)"
- Port 8000 back up after start, same 3 models listed
- Test generation curl to /v1/chat/completions returned no visible content (empty parse result)

## Concepts
- TurboQuant MLX serve
- tq_switch.sh
- model serving restart

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`

_Importance: 5 · Confidence: 1_
