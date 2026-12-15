---
type: CommandRun
title: System Resource Usage Inspection
description: Top 15 Python processes by memory (RSS)
resource: agentmemory://observation/obs_mtbf9z8o_6cec748aa5ff
tags: ["process monitoring", "memory consumption", "RSS", "Python subprocesses", "commandrun"]
timestamp: 2026-08-27T11:11:25.603278+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 3
confidence: 1
---
# Summary

Executed a shell command to identify the most memory-intensive Python processes. This revealed that the turboquant_mlx serving a Qwen3 model is the primary consumer of system memory.

## Facts
- The highest memory consumer is a turboquant_mlx server (PID 16636) using ~5050.7 MB RSS.
- Turboquant server is running model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 on port 8000.
- Several hermes-related processes (hermes serve, hermes_cli.main, hermes-agent) are running.
- Multiple tui_gateway processes are active using Miniconda Python 3.13.

## Concepts
- process monitoring
- memory consumption
- RSS
- Python subprocesses

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 3 · Confidence: 1_
