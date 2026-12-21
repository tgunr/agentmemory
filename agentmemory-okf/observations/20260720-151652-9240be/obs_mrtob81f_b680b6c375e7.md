---
type: CommandRun
title: Measured qwen3-max API latency and checked timeout env vars
description: Terminal command run to benchmark LLM consolidation call and inspect .env timeout settings
resource: agentmemory://observation/obs_mrtob81f_b680b6c375e7
tags: ["LLM latency benchmarking", "API timeout configuration", "OpenRouter-compatible endpoint", "curl performance measurement", "commandrun"]
timestamp: 2026-07-20T20:24:46.703289+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Checked timeout environment variables in the agentmemory .env file (none found) and measured qwen3-max completion latency over the kilo.ai OpenRouter-compatible endpoint. The API call returned in approximately 2.1 seconds, providing a baseline for realistic consolidation-size prompt performance.

## Facts
- grep for AGENTMEMORY_LLM_TIMEOUT_MS and OPENAI_TIMEOUT_MS in /Users/davec/.agentmemory/.env returned no matching lines
- curl POST to https://api.kilo.ai/api/openrouter/chat/completions with model qwen3-max and --max-time 90 completed in 2.106s real time
- Response ID: gen-1784579084-ykwqQ1wJhX3wAKnWDlXn, model: qwen/qwen3-max, provider: Alibaba, finish_reason: stop
- Request used max_tokens: 300 and a ~40-session consolidation-size prompt
- Exit code was 0 with no error

## Concepts
- LLM latency benchmarking
- API timeout configuration
- OpenRouter-compatible endpoint
- curl performance measurement

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
