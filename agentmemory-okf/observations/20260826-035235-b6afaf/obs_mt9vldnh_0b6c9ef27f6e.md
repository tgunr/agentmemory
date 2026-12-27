---
type: CommandRun
title: Kill stale MLX serve on port 8008 and check memory
description: Terminal command flagged for self-termination risk, auto-approved, exit code 255
resource: agentmemory://observation/obs_mt9vldnh_0b6c9ef27f6e
tags: ["process management", "port conflict resolution", "MLX model serving", "memory monitoring RSS", "self-termination protection", "commandrun"]
timestamp: 2026-08-26T09:12:39.003105+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to kill a stale turboquant_mlx.serve process on port 8008, verify the port was free, list running model serves, and check RSS memory for the qwen3-8b serve. The command was flagged for potential self-termination via pgrep/pidof expansion but was auto-approved. It exited with code 255, suggesting it did not complete successfully.

## Facts
- Command used pkill -f "turboquant_mlx.serve.*--port 8008" to kill stale process
- Checked HTTP status via curl to http://127.0.0.1:8008/v1/models
- Listed running serves with pgrep -fl "turboquant_mlx.serve --model"
- Attempted to read RSS memory for qwen3-8b model serve process
- Exit code 255 indicates command failure or interruption
- Flagged by smart approval for "kill process via pgrep/pidof expansion (self-termination)"
- Command was auto-approved despite the flag
- Workdir: /Users/davec

## Concepts
- process management
- port conflict resolution
- MLX model serving
- memory monitoring RSS
- self-termination protection

_Importance: 5 · Confidence: 1_
