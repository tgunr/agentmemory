---
type: discovery
title: System Python Process Snapshot
description: Analysis of top memory-consuming Python processes
resource: agentmemory://observation/obs_mtbf9xrl_11c6c76deb3e
tags: ["process monitoring", "RSS memory usage", "MLX model serving", "turboquant-mlx", "discovery"]
timestamp: 2026-08-27T11:11:23.690429+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 3
confidence: 1
---
# Summary

Ran a python-examine snapshot script to identify memory hogs. The turboquant-mlx model server is consuming the vast majority of system RAM, making it the primary candidate for resource management.

## Facts
- Top consumer: pid 16636 (turboquant_mlx.serve) using 5051.1 MB RSS
- Total Python processes: 212, total RSS: 5971 MB
- Model server uses qwen3-8b-tq4 at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Agent runtime processes (tui_gateway, hermes, gateway) must not be killed

## Concepts
- process monitoring
- RSS memory usage
- MLX model serving
- turboquant-mlx

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 3 · Confidence: 1_
