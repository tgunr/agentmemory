---
type: FileRead
title: Viewed LLM benchmark harness script
description: scripts/bench_harness.py displayed via skill_view
resource: agentmemory://observation/obs_mtbl8sy8_a2f9a363a18b
tags: ["LLM benchmarking", "SSE streaming", "OpenAI-compatible API", "Metal JIT warmup", "RSS memory monitoring", "TTFT measurement", "fileread"]
timestamp: 2026-08-27T13:58:28.485572+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full contents of scripts/bench_harness.py, a Python benchmark harness for local LLM inference. It sends streaming chat completion requests, parses SSE delta chunks to compute TTFT and output tokens, and samples server RSS every 0.3s to track peak memory. A warmup pass absorbs initial Metal JIT/dispatch latency so measured TTFT reflects steady-state performance.

## Facts
- File: scripts/bench_harness.py, skill name: local-llm-inference-benchmark
- Streams chat completions over OpenAI-compatible /v1/chat/completions endpoint with SSE parsing
- Measures TTFT (time to first token), tokens per second, peak RSS via ps sampling thread
- Includes warmup request to absorb Metal JIT / first-load dispatch before timed runs
- Supports turboquant_mlx.serve, serve_vlm, mlx_lm.server, and Ollama OpenAI endpoint
- CLI args: --base-url, --model, --prompts, --out, --serve-pid, --max-tokens, --warmup

## Concepts
- LLM benchmarking
- SSE streaming
- OpenAI-compatible API
- Metal JIT warmup
- RSS memory monitoring
- TTFT measurement

## Files
- `scripts/bench_harness.py`

_Importance: 5 · Confidence: 1_
