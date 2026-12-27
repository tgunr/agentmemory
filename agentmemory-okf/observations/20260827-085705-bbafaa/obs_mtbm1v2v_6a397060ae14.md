---
type: CommandRun
title: Benchmark harness run on qwen3-8b-tq4 via turboquant MLX serve
description: Three prompts (code, reason, explain) at 400 max tokens, peak RSS 4186 MB
resource: agentmemory://observation/obs_mtbm1v2v_6a397060ae14
tags: ["benchmark harness", "turboquant MLX", "TTFT and throughput", "qwen3-8b-tq4", "commandrun"]
timestamp: 2026-08-27T14:21:04.277017+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Ran the benchmark harness against the turboquant MLX server serving qwen3-8b-tq4 with three prompts at 400 max tokens each. The code and reason prompts reported no TTFT (likely generation-only timing) with low throughput around 8-9 tps, while the explain prompt showed a 40.4s time-to-first-token then 135.5 tps. Peak memory stayed around 4.19 GB.

## Facts
- TQ serve PID 432 on http://localhost:8000, model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- code prompt: ttft=None, 400 tokens, 8.64 tps, 46.29s total, 4171.9 MB RSS
- reason prompt: ttft=None, 400 tokens, 9.05 tps, 44.21s total, 4178.7 MB RSS
- explain prompt: ttft=40.449s, 400 tokens, 135.5 tps, 43.4s total, 4186.6 MB RSS
- Peak RSS 4186.56 MB; max-tokens 400; output saved to /tmp/tq_8b.json

## Concepts
- benchmark harness
- turboquant MLX
- TTFT and throughput
- qwen3-8b-tq4

## Files
- `/tmp/bench_harness.py`
- `/tmp/prompts.json`
- `/tmp/tq_8b.json`

_Importance: 5 · Confidence: 1_
