---
type: CommandRun
title: AgentMemory health check returns healthy status
description: Terminal curl health check to local AgentMemory API on port 3111
resource: agentmemory://observation/obs_my1cjrbo_e51e70d2b143
tags: ["health check", "AgentMemory", "API monitoring", "circuit breaker", "system metrics", "commandrun"]
timestamp: 2026-12-24T09:15:52.980044+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 3
confidence: 1
---
# Summary

A terminal health check was executed against the local AgentMemory API using a bearer token from ~/.agentmemory/.env. The API returned HTTP 200 with a "healthy" status, closed circuit breaker, and detailed function metrics for memory compression and summarization, indicating the system is operational despite high failure counts in some functions.

## Facts
- SECRET_LEN=64 (AGENTMEMORY_SECRET loaded from ~/.agentmemory/.env)
- HTTP_200 response in 0.010086s from http://127.0.0.1:3111/agentmemory/health
- System status: "healthy", circuitBreaker state: "closed" with 0 failures
- eventLoopLagMs: 1.267, kvConnectivity: ok (2.9ms latency)
- uptimeSeconds: 85660.476 (~23.8 hours)
- mem::compress: 140603 total calls, 76005 failures, 64598 successes, avg latency 16805ms, quality 99.91
- mem::summarize: 56267 total calls, 45286 failures, 10981 successes, avg latency 4632ms, quality 97.98
- Workers: agentmemory (node v0.25.1, 321 functions, 15 active), compose (rust v0.25.1), configuration (engine v0.25.1), http (rust v0.22.7)

## Concepts
- health check
- AgentMemory
- API monitoring
- circuit breaker
- system metrics

## Files
- `/tmp/hermes-okf-health.out`
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
