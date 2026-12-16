---
type: file_write
title: Create free-model benchmark harness
description: Implementation of bench_free_models.py
resource: agentmemory://observation/obs_mt4ny5w1_3db82f8ab495
tags: ["LLM benchmarking", "API gateway", "User-Agent spoofing", "reasoning effort", "benchmark harness", "file_write"]
timestamp: 2026-08-22T17:39:47.659752+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 6
confidence: 1
---
# Summary

Created a benchmarking script to evaluate free LLM models from Nous and Kilo. The script manages provider-specific quirks, authentication, and reasoning/content extraction patterns to ensure consistent benchmarking across different model architectures.

## Facts
- Supports Nous Inference API and Kilo AI Gateway providers.
- Uses a Safari User-Agent to bypass Cloudflare/WAF 403 errors.
- Handles specific model behaviors like tencent/hy3:free and stealth/ox-alpha regarding reasoning fields.
- Kilo free models allow anonymous access (200 req/hr per IP).
- Uses Python 3 standard library only for minimal dependencies.

## Concepts
- LLM benchmarking
- API gateway
- User-Agent spoofing
- reasoning effort
- benchmark harness

## Files
- `/Users/davec/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`

_Importance: 6 · Confidence: 1_
