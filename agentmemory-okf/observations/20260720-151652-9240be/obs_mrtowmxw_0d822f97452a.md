---
type: file_write
title: LLM timeout circuit-breaker diagnosis document written
description: skill_manage wrote references/llm-timeout-model-diagnosis.md to hermes-service-debugging skill
resource: agentmemory://observation/obs_mrtowmxw_0d822f97452a
tags: ["LLM timeout / circuit-breaker", "mem::summarize / mem::compress", "ResilientProvider / CircuitBreaker", "Kilo model validation", "LLM latency benchmarking", "file_write"]
timestamp: 2026-07-20T20:41:25.792101+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

A diagnostic markdown file was created documenting how LLM model latency causes circuit-breaker trips and empty consolidated memory. The document provides diagnosis steps using the health endpoint, model validation against Kilo, and a real latency benchmark table to tie observed slowness to specific models.

## Facts
- File written: /Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/references/llm-timeout-model-diagnosis.md
- Root cause: slow LLM model (~20s/call) triggers viewer proxy 10s abort at src/viewer/server.ts:442, causing "upstream timeout" 504, which trips per-provider CircuitBreaker open and silences all LLM-backed extraction
- mem::summarize and mem::compress each get their own ResilientProvider/CircuitBreaker with no sharing, so 69 healthy summaries can coexist with a tripped consolidate breaker
- Health endpoint http://127.0.0.1:3111/agentmemory/health exposes per-function latency, failure counts, and circuitBreaker.state (closed|open|half-open); breaker auto-recovers open→half-open after 30s
- qwen3:latest is invalid at Kilo (400 error); valid qwen3 models are qwen3-max or qwen/qwen3-coder
- Benchmark latencies (~2800-token prompt): qwen3-max 12.9s, qwen/qwen3-coder 8.0s, deepseek/deepseek-chat 11.4s, gemini-2.5-flash 5.3s, gpt-4o-mini 3.3s; healthy fast model sits at 3-6s

## Concepts
- LLM timeout / circuit-breaker
- mem::summarize / mem::compress
- ResilientProvider / CircuitBreaker
- Kilo model validation
- LLM latency benchmarking

## Files
- `/Users/davec/.hermes/profiles/ai/skills/hermes-service-debugging/references/llm-timeout-model-diagnosis.md`

_Importance: 6 · Confidence: 1_
