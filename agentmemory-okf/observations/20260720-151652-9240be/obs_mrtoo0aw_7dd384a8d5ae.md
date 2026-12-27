---
type: CommandRun
title: Benchmark run comparing LLM models
description: python3 /tmp/bench.py execution
resource: agentmemory://observation/obs_mrtoo0aw_7dd384a8d5ae
tags: ["LLM benchmarking", "model comparison", "latency and output length", "commandrun"]
timestamp: 2026-07-20T20:34:43.202242+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

Ran the benchmark script to compare five LLM models on a ~11k char prompt. gpt-4o-mini was fastest (3.3s) but produced the shortest output (1253 chars); qwen3-max was slowest (12.9s) but produced the longest output (3518 chars). All models completed successfully.

## Facts
- Prompt size: 11221 chars (~2805 tokens)
- qwen3-max: 12.9s, 3518 chars, routed=qwen/qwen3-max
- gpt-4o-mini: 3.3s, 1253 chars, routed=openai/gpt-4o-mini
- gemini-2.5-flash: 5.3s, 2937 chars, routed=google/gemini-2.5-flash
- deepseek/deepseek-chat: 11.4s, 1632 chars, routed=deepseek/deepseek-chat
- qwen/qwen3-coder: 8.0s, 3350 chars, routed=alibaba/qwen3-coder
- Exit code 0, no errors

## Concepts
- LLM benchmarking
- model comparison
- latency and output length

## Files
- `/tmp/bench.py`

_Importance: 4 · Confidence: 1_
