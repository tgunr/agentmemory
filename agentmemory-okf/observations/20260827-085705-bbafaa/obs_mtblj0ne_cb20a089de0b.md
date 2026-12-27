---
type: CommandRun
title: Benchmark harness failed with timeout against TurboQuant 8B server
description: Ran bench_harness.py against localhost:8000 serving qwen3-8b-tq4
resource: agentmemory://observation/obs_mtblj0ne_cb20a089de0b
tags: ["LLM inference benchmarking", "HTTP connection timeout", "MLX model server", "qwen3-8b-tq4", "commandrun"]
timestamp: 2026-08-27T14:06:25.031686+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A benchmark harness was launched against a locally running TurboQuant 8B Qwen3 MLX model server on port 8000, but the warmup phase failed due to a read timeout after 300 seconds, causing the command to exit with code 255 without producing benchmark output.

## Facts
- Command executed: python3 /tmp/bench_harness.py --base-url http://localhost:8000 --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --prompts /tmp/prompts.json --out /tmp/tq_8b.json --serve-pid 16636 --max-tokens 400
- Server identified as TurboQuant 8B live on port 8000 with pid 16636
- Error: HTTPConnectionPool(host='localhost', port=8000): Read timed out. (read timeout=300)
- Exit code: 255; output stated "running code... warmup err"

## Concepts
- LLM inference benchmarking
- HTTP connection timeout
- MLX model server
- qwen3-8b-tq4

## Files
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/tq_8b.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
