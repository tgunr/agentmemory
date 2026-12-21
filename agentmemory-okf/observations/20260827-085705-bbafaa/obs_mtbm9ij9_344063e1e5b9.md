---
type: CommandRun
title: Smoke-run local-llm benchmark harness against MLX server on port 8000
description: Harness executed successfully (exit 0); RSS measurement reported 0.0MB
resource: agentmemory://observation/obs_mtbm9ij9_344063e1e5b9
tags: ["local LLM inference benchmark", "MLX engine", "time to first token (TTFT)", "tokens per second throughput", "peak RSS memory measurement", "smoke test", "commandrun"]
timestamp: 2026-08-27T14:27:01.267474+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A smoke test of the local-llm-inference-benchmark harness ran successfully against an MLX-served Qwen3-8B turboquant model on localhost:8000, producing 7 tokens at 13.9 tok/s with 0.672s TTFT and 1.18s total latency. The zeroed rss/peak_rss_mb indicates memory sampling isn't wired up for the MLX engine path, which is a gap to fix for accurate benchmarking.

## Facts
- Harness path: /Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/scripts/bench_harness.py
- Python interpreter: /opt/homebrew/Caskroom/miniconda/base/bin/python3
- Base URL: http://localhost:8000; model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Flags used: --prompts /tmp/smoke.json --out /tmp/smoke.out --thinking off --engine mlx --ttft-mode any --max-tokens 30
- Result: ttft=0.672s, toks=7, tps=13.9, total=1.18s, rss=0.0MB, exit 0
- Final summary line: "DONE peak_rss_mb 0.0" — peak RSS is not being recorded for the MLX engine

## Concepts
- local LLM inference benchmark
- MLX engine
- time to first token (TTFT)
- tokens per second throughput
- peak RSS memory measurement
- smoke test

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/scripts/bench_harness.py`
- `/tmp/smoke.json`
- `/tmp/smoke.out`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 4 · Confidence: 1_
