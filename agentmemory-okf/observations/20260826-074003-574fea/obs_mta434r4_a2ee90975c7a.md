---
type: CommandRun
title: Inspect processes and listeners on port 8000
description: Terminal command: ps aux, lsof, uptime, vm_stat
resource: agentmemory://observation/obs_mta434r4_a2ee90975c7a
tags: ["port 8000", "turboquant-mlx", "MLX model serving", "process inspection", "commandrun"]
timestamp: 2026-08-26T13:10:24.197458+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A terminal inspection command was run to find processes related to port 8000, MLX/turboquant/vLLM servers, and system load/memory pressure. The output identified a turboquant_mlx serve process (PID 20567) hosting qwen3-14b-tq4 on 127.0.0.1:8000 using Metal acceleration, along with numerous imcp-server processes from iMCP.app, an Ollama llama-server on port 49409, and VS Code server processes. The captured output was truncated before showing the lsof, uptime, and vm_stat sections.

## Facts
- turboquant_mlx serve process PID 20567 runs on 127.0.0.1:8000 with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, metal-cache-limit-gb 4, prompt-concurrency 1
- Multiple iMCP.app imcp-server processes are running (PIDs 4125, 26263, 31727, 4993, 47239, 79649, 35729, and others)
- Ollama llama-server runs on 127.0.0.1:49409 with model blob sha256-a8cc1361f...
- VS Code server processes are active (fileWatcher and server-main with remotessh connection token)
- lsof TCP:8000, uptime, and vm_stat sections were truncated in the captured output

## Concepts
- port 8000
- turboquant-mlx
- MLX model serving
- process inspection

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
