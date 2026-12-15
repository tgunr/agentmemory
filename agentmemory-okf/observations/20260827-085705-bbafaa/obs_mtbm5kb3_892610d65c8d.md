---
type: FileRead
title: Read benchmark harness script
description: Inspecting scripts/bench_harness.py
resource: agentmemory://observation/obs_mtbm5kb3_892610d65c8d
tags: ["LLM benchmarking", "Time To First Token (TTFT)", "SSE parsing", "RSS monitoring", "OpenAI-compatible API", "fileread"]
timestamp: 2026-08-27T14:23:56.938772+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

The user viewed the content of the local-llm-inference-benchmark script. This script is used to evaluate LLM performance by simulating client requests and monitoring server-side resource usage.

## Facts
- The script is a Python-based benchmark harness for OpenAI-compatible LLM endpoints.
- It measures Time To First Token (TTFT), tokens per second (tok/s), and peak Resident Set Size (RSS).
- It uses a background thread to sample the memory usage (RSS) of a specific process ID (PID).
- Includes a warmup phase to mitigate Metal JIT/dispatch latency effects on TTFT.
- Supports streaming SSE (Server-Sent Events) parsing for completion metrics.

## Concepts
- LLM benchmarking
- Time To First Token (TTFT)
- SSE parsing
- RSS monitoring
- OpenAI-compatible API

## Files
- `scripts/bench_harness.py`

_Importance: 3 · Confidence: 1_
