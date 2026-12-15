---
type: file_write
title: Create benchmarking script for Nous Research API
description: Writing /tmp/free_bench.py to test multiple models
resource: agentmemory://observation/obs_mt4hc5sf_7bfa69745238
tags: ["LLM benchmarking", "API latency measurement", "Token usage tracking", "inference API", "file_write"]
timestamp: 2026-08-22T14:34:43.403202+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

Created a Python script to automate benchmarking of different LLM models via the Nous Research inference API. The script measures response time, token consumption, and success rates for a set of predefined prompts.

## Facts
- Script tests three models: tencent/hy3:free, upstage/solar-pro4:free, and stealth/ox-alpha
- Uses an auth token from /Users/davec/.hermes/shared/nous_auth.json
- Benchmarks performance (latency) and token usage (prompt/completion) for three specific prompts
- Results are saved to /tmp/free_bench_results.json

## Concepts
- LLM benchmarking
- API latency measurement
- Token usage tracking
- inference API

## Files
- `/tmp/free_bench.py`

_Importance: 4 · Confidence: 1_
