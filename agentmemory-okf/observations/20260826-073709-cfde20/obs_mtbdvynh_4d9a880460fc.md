---
type: CommandRun
title: Inspect high-memory Python processes
description: Checking resource usage of active Python services
resource: agentmemory://observation/obs_mtbdvynh_4d9a880460fc
tags: ["process monitoring", "memory management", "MLX", "python serving", "commandrun"]
timestamp: 2026-08-27T10:32:32.043194+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 4
confidence: 1
---
# Summary

The user ran a process inspection to identify high-memory Python consumers. This revealed that the turboquant-mlx serving process (running a Qwen3 model via MLX) is the primary consumer of system memory.

## Facts
- PID 88060 is consuming ~1.9 GB RSS, running turboquant_mlx.serve with a qwen3-14b model.
- PID 81021 is consuming ~270 MB RSS, running hermes_cli.main.
- PID 50694 is consuming ~305 MB RSS, running hermes serve.
- The turboquant-mlx process is hosted at 127.0.0.1:8000.

## Concepts
- process monitoring
- memory management
- MLX
- python serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 4 · Confidence: 1_
