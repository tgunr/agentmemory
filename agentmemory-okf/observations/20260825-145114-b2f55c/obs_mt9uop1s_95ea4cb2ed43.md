---
type: CommandRun
title: Check and attempt to kill turboquant_mlx.serve on port 8080
description: Workdir: /Users/davec
resource: agentmemory://observation/obs_mt9uop1s_95ea4cb2ed43
tags: ["process management", "LLM model serving", "turboquant_mlx.serve", "port 8080", "commandrun"]
timestamp: 2026-08-26T08:47:14.125694+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A terminal command listed running turboquant_mlx.serve processes, identified a Qwen3-14B instance on port 8080 and a Qwen3-8B instance on port 8008, then attempted to terminate the port 8080 process. The command exited with code 255, possibly because an ssh process matched the pgrep pattern. This is routine process lifecycle management for local LLM inference servers.

## Facts
- PID 23144 running turboquant_mlx.serve with qwen3-14b-tq4 model on port 8080
- PID 66925 running turboquant_mlx.serve with qwen3-8b-tq4 model on port 8008
- Command attempted graceful kill of port 8080 processes, then hard kill if still responsive
- Exit code 255, likely due to ssh process appearing in pgrep output
- Command was flagged for force kill processes and auto-approved by smart approval

## Concepts
- process management
- LLM model serving
- turboquant_mlx.serve
- port 8080

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
