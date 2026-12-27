---
type: CommandRun
title: Benchmark of 7 free LLM models across 3 prompt tiers
description: Ran /tmp/bench7.py on OpenRouter models; all 19 calls succeeded, 101.2s total
resource: agentmemory://observation/obs_mt4hso9c_0765e4f335de
tags: ["LLM model benchmarking", "latency measurement", "prompt difficulty tiers (conceptual / how-to / domain)", "OpenRouter free models", "benchmark results JSON", "commandrun"]
timestamp: 2026-08-22T14:47:33.836490+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

A multi-model benchmark was run locally to compare response latency and behavior across three prompt difficulty tiers for several free OpenRouter models. All calls succeeded, but latency varied dramatically, with laguna-xs-2.1 taking over a minute per query while step-3.7-flash answered in under 15s. Results were persisted to JSON for later comparison.

## Facts
- Benchmark script /tmp/bench7.py completed with exit code 0, writing results to /tmp/bench7_results.json.
- 19 model/prompt combinations tested across 3 prompt tiers: P1 conceptual, P2 how-to (scoped), P3 domain.
- All 19 requests returned OK; output lengths ranged 224-350 tokens, input lengths 24-110 tokens.
- Models tested: upstage/solar-pro4:free, tencent/hy3:free, stealth/ox-alpha, meituan/longcat-2.0:free, poolside/laguna-s-2.1:free, stepfun/step-3.7-flash:free, poolside/laguna-xs-2.1:free.
- Latency ranged 4.9s to 75.4s; stepfun/step-3.7-flash:free was fastest (6.6s, 7.2s, 8.0s per tier), poolside/laguna-xs-2.1:free slowest (64.8s, 68.6s, 75.4s per tier).
- upstage/solar-pro4:free and tencent/hy3:free produced shorter outputs (256 and 266-350 tokens) and lower latency (4.9-15.2s).
- Total wall time was 101.2s.

## Concepts
- LLM model benchmarking
- latency measurement
- prompt difficulty tiers (conceptual / how-to / domain)
- OpenRouter free models
- benchmark results JSON

## Files
- `/tmp/bench7.py`
- `/tmp/bench7_results.json`

_Importance: 5 · Confidence: 1_
