---
type: CommandRun
title: Benchmark TTFT and Total Latency
description: Comparing Turboquant 8B (MLX) vs Ollama 8B
resource: agentmemory://observation/obs_mtbm412p_79bc5c9d250e
tags: ["TTFT (Time To First Token)", "latency benchmarking", "MLX", "Ollama", "inference performance", "commandrun"]
timestamp: 2026-08-27T14:22:45.358746+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A benchmarking script was created and executed to compare Time To First Token (TTFT) and total latency between a local MLX-based Turboquant 8B model and an Ollama-hosted Qwen3 model. The results show the MLX implementation is much faster, while the Ollama implementation failed to report TTFT correctly in the script.

## Facts
- Turboquant 8B (MLX) TTFT: ~1.68s and ~0.95s
- Turboquant 8B (MLX) Total: ~4.00s and ~2.99s
- Ollama 8B TTFT: -1.00s (failed to capture first token delta)
- Ollama 8B Total: ~8.51s and ~8.08s
- Turboquant is significantly faster than Ollama for these prompts

## Concepts
- TTFT (Time To First Token)
- latency benchmarking
- MLX
- Ollama
- inference performance

## Files
- `/tmp/ttft.py`

_Importance: 5 · Confidence: 1_
