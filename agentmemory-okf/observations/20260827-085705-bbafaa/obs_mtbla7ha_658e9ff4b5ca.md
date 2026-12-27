---
type: file_write
title: Write benchmark harness script for LLM inference metrics
description: Created /private/tmp/bench_harness.py (4371 bytes)
resource: agentmemory://observation/obs_mtbla7ha_658e9ff4b5ca
tags: ["benchmark harness", "SSE streaming", "OpenAI-compatible API", "TTFT (time to first token)", "tokens per second", "RSS memory monitoring", "file_write"]
timestamp: 2026-08-27T13:59:33.980233+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Wrote a Python benchmark harness that streams chat completions from OpenAI-compatible endpoints and measures TTFT, token throughput, and peak RSS. The script warms up the server, iterates over prompts from a JSON file, parses SSE deltas for first-token timing and completion token counts, and samples server RSS via ps. This enables standardized performance comparison across different MLX and LLM serving backends.

## Facts
- Wrote 4371 bytes to /private/tmp/bench_harness.py
- Script benchmarks OpenAI-compatible chat completion endpoints (turboquant_mlx.serve / serve_vlm, mlx_lm.server, Ollama OpenAI endpoint, etc.)
- Records TTFT (time to first token), tokens per second, and peak RSS memory usage
- Uses SSE streaming with stream_options.include_usage; samples server RSS via ps command in a daemon thread every 0.3s
- Accepts --base-url, --model, --prompts, --out, --serve-pid, --max-tokens, --warmup arguments
- lint status: ok, dirs_created: true, verified: true

## Concepts
- benchmark harness
- SSE streaming
- OpenAI-compatible API
- TTFT (time to first token)
- tokens per second
- RSS memory monitoring

## Files
- `/private/tmp/bench_harness.py`

_Importance: 5 · Confidence: 1_
