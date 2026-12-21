---
type: CommandRun
title: Inspect turboquant_mlx serve process memory and other MLX processes
description: Diagnosing memory footprint of local Qwen3 MLX server and related processes
resource: agentmemory://observation/obs_mtbepcms_32076679c0c3
tags: ["turboquant_mlx", "MLX local LLM serving", "process memory RSS/VSZ", "tq4 quantization", "Metal cache limit", "commandrun"]
timestamp: 2026-08-27T10:55:23.186082+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 3
confidence: 1
---
# Summary

Ran a process-tree/memory inspection of the local turboquant-mlx serve instance and any other turboquant/mlx processes. The serve process is confirmed alive on 127.0.0.1:8000 with a 4GB Metal cache limit and single prompt concurrency, but its RSS is tiny (~4MB), suggesting the 14B model weights are not resident in this process or are mapped lazily/shared. Two tui_gateway slash_worker processes also reference tq4-quantized Qwen3 models, which matters for total memory accounting across the local MLX setup.

## Facts
- Server process PID 88060 runs .venv/bin/python -m turboquant_mlx.serve with --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1
- PID 88060 RSS is only 4064 KB (~4 MB) with VSZ 493476112 KB, indicating the model weights are likely mapped/shared or not currently resident
- Two other related processes: PID 23181 (miniconda python3.13) tui_gateway.slash_worker session-key 20260826_102819_215d61 using qwen3-14b-tq4 model, RSS 2176 KB
- PID 37187 (pyenv python3.13.2) tui_gateway.slash_worker session-key 20260826_152548_e44258 using qwen3-8b-tq4 model, RSS 2672 KB
- Command exit code 0; grep filter excluded itself via grep -v grep

## Concepts
- turboquant_mlx
- MLX local LLM serving
- process memory RSS/VSZ
- tq4 quantization
- Metal cache limit

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 3 · Confidence: 1_
