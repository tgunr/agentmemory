---
type: CommandRun
title: Check AgentMemory Health Metrics
description: Querying local health endpoint for service performance
resource: agentmemory://observation/obs_mxmsvicf_c360d6d45f81
tags: ["service health monitoring", "circuit breaker pattern", "function metrics", "agentmemory", "commandrun"]
timestamp: 2026-12-14T04:56:22.431403+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

The agent queried the internal AgentMemory health API to assess the performance of compression and summarization functions. The results show a high failure rate for both functions, although the circuit breaker remains closed.

## Facts
- Service endpoint: http://127.0.0.1:3111/agentmemory/health
- mem::compress metrics: 30,951 successes, 67,609 failures, avg latency ~17.4s, quality score 100
- mem::summarize metrics: 6,944 successes, 45,142 failures, avg latency ~4.1s, quality score 85
- Circuit breaker state is 'closed' with 0 failures

## Concepts
- service health monitoring
- circuit breaker pattern
- function metrics
- agentmemory

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
