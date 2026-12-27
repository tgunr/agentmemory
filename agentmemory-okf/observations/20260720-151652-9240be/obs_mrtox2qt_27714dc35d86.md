---
type: discovery
title: LLM timeout/circuit-breaker root cause diagnosis
description: Viewed references/llm-timeout-model-diagnosis.md (hermes-service-debugging skill)
resource: agentmemory://observation/obs_mrtox2qt_27714dc35d86
tags: ["LLM timeout / circuit-breaker diagnosis", "CircuitBreaker pattern", "mem::summarize / mem::consolidate-pipeline", "ResilientProvider", "Kilo API model validation", "discovery"]
timestamp: 2026-07-20T20:41:46.273194+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-service-debugging skill reference documenting LLM timeout/circuit-breaker root cause analysis. The document explains that slow LLM models (~20s/call) cause the viewer proxy to abort at 10s, producing 504 errors that trip per-provider CircuitBreakers and silently no-op all LLM-backed extraction. It provides diagnosis via the health endpoint, model validation against Kilo, and a benchmark table tying latency to specific models.

## Facts
- Layer 2 consolidation returning circuit_breaker_open or {"error":"upstream timeout"} is caused by LLM model latency (~20s/call), not a code bug
- Viewer proxy aborts at 10s (src/viewer/server.ts:442), producing 504 upstream timeout that trips per-provider CircuitBreaker
- mem::summarize and mem::consolidate-pipeline each have independent ResilientProvider/CircuitBreaker; 69 healthy summaries can coexist with tripped consolidate breaker
- Health endpoint exposes per-function latency/failure counts; mem::summarize avg ~20000ms with 0 failures confirms model bottleneck; healthy model sits at 3-6s
- OPENAI_MODEL is read at worker boot; .env edits after start don't affect running process
- qwen3:latest is rejected by Kilo (400); valid qwen3 models are qwen3-max (~12.9s) and qwen/qwen3-coder (~8.0s)

## Concepts
- LLM timeout / circuit-breaker diagnosis
- CircuitBreaker pattern
- mem::summarize / mem::consolidate-pipeline
- ResilientProvider
- Kilo API model validation

## Files
- `references/llm-timeout-model-diagnosis.md`

_Importance: 5 · Confidence: 1_
