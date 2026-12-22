---
type: CommandRun
title: Load test Qwen3-8b MLX server with 5 sequential requests
description: Local turboquant-mlx.serve endpoint on port 8000
resource: agentmemory://observation/obs_mupwbubb_2ff1a27a3205
tags: ["MLX model serving", "LLM inference load testing", "memory usage monitoring", "turboquant", "qwen3-8b", "commandrun"]
timestamp: 2026-10-01T18:57:14.804668+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a 5-request load test against a locally served Qwen3-8b MLX model via the turboquant-mlx.serve HTTP endpoint. Every request completed successfully but hit the 200-token max_tokens cap, producing roughly consistent latency around 21-29 seconds. Post-test RSS showed the server process consuming 5.14 GB of memory, indicating substantial model weight residency.

## Facts
- Sent 5 sequential POST requests to http://127.0.0.1:8000/v1/chat/completions using model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- All requests returned HTTP 200 with completion_tokens=200 and finish_reason=length (hit max_tokens limit)
- Request latencies: 21.09s, 20.93s, 23.21s, 24.02s, 28.90s
- RSS memory after 5 requests: 5.14 GB, pid 86528
- Responses saved to /tmp/s1.json through /tmp/s5.json
- Command was flagged by security scan (HIGH) and auto-approved by smart approval

## Concepts
- MLX model serving
- LLM inference load testing
- memory usage monitoring
- turboquant
- qwen3-8b

## Files
- `/tmp/s1.json`
- `/tmp/s2.json`
- `/tmp/s3.json`
- `/tmp/s4.json`
- `/tmp/s5.json`

_Importance: 5 · Confidence: 1_
