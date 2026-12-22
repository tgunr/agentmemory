---
type: discovery
title: free-model-benchmark skill viewed
description: Viewing skill definition for benchmarking free Nous models
resource: agentmemory://observation/obs_muo1ztzo_0a535ccd683b
tags: ["API benchmarking", "Nous Inference API", "Cloudflare WAF", "LLM reasoning quirks", "discovery"]
timestamp: 2026-09-30T12:00:19.856104+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Viewed the free-model-benchmark skill definition, which provides a Python harness to empirically compare Nous-hosted free models by calling the live API, measuring latency and tokens, and capturing answers. The skill includes critical gotchas about Cloudflare WAF user-agent requirements and model-specific reasoning quirks that must be preserved when using the harness.

## Facts
- Skill name: free-model-benchmark, version 1.0.0, author Hermes Agent, license MIT
- Benchmarks free Nous models for latency and answer quality using live API calls
- Script path: ~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py
- Supports providers: nous (requires auth token at ~/.hermes/shared/nous_auth.json or NOUS_API_KEY) and kilo (anonymous free models)
- Cloudflare WAF blocks non-browser user agents (HTTP 403 code 1010); must send Safari/Chrome User-Agent header on every request
- tencent/hy3:free requires reasoning_effort: "none" for normal content; mandatory reasoning models need include_reasoning: true + reasoning_effort: "low"
- Default settings: max-tokens 350, workers 6, per-request timeout 150s
- Auto-discovers free models from provider /models list (price=0 for prompt and completion)

## Concepts
- API benchmarking
- Nous Inference API
- Cloudflare WAF
- LLM reasoning quirks

## Files
- `~/.hermes/skills/mlops/free-model-benchmark/scripts/bench_free_models.py`

_Importance: 5 · Confidence: 1_
