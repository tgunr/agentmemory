---
type: CommandRun
title: AgentMemory status check reveals half-open circuit breaker and degraded functions
description: POST tool call hook observing terminal query to localhost:3111 agentmemory API
resource: agentmemory://observation/obs_mwutzmmj_bab738fdd310
tags: ["circuit breaker", "AgentMemory API health check", "embedding provider", "function latency and failure monitoring", "commandrun"]
timestamp: 2026-11-24T15:10:01.291797+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command polled the AgentMemory status API on localhost:3111 using a secret from ~/.agentmemory/.env. The response shows a half-open circuit breaker and two functions with extremely high failure counts and roughly 28-second average latency, indicating severe degradation in the memory provider integration.

## Facts
- Command queried http://localhost:3111/agentmemory/status with Bearer token extracted from ~/.agentmemory/.env
- Circuit breaker state is half-open with 1 failure, lastFailureAt=1795532943068, openedAt=1795532943058
- Embeddings provider is local (384 dims); LLM route is openai · kilo-auto/efficient · api.kilo.ai
- Two functions listed with function_id None: failures=32046 avgLatency=28761.0ms and failures=5490 avgLatency=27729.6ms
- Command completed in 20026 ms with exit code 0 and no error

## Concepts
- circuit breaker
- AgentMemory API health check
- embedding provider
- function latency and failure monitoring

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
