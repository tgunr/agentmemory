---
type: CommandRun
title: Agentmemory health poll: circuit breaker closed, high failure counts
description: Two-point health check 120s apart on local agentmemory service
resource: agentmemory://observation/obs_mxuh3po3_c2cd56b084a1
tags: ["agentmemory health endpoint", "circuit breaker state", "function metrics instrumentation", "mem::compress", "mem::summarize", "memory compression pipeline", "polling observability", "commandrun"]
timestamp: 2026-12-19T13:48:59.187029+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

A health-check script sampled the agentmemory service twice with a 120s sleep in between to observe circuit breaker state and per-function metrics. The circuit breaker remained closed, but cumulative failure counts are very high relative to successes (mem::compress ~61% failure rate, mem::summarize ~82% failure rate), and throughput in the window was minimal: only 7 compress successes plus 1 failure, with no summarize activity at all. The 120s timeout was requested via a 300s tool timeout, and the command succeeded.

## Facts
- Endpoint polled: http://127.0.0.1:3111/agentmemory/health with Bearer auth sourced from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env
- t0: circuitBreaker state = closed; mem::compress successCount 44362, failureCount 68861, avgLatencyMs ~16796
- t0: mem::summarize successCount 10048, failureCount 45192, avgLatencyMs ~4472
- t120: circuitBreaker still closed; mem::compress successCount 44369 (+7), failureCount 68862 (+1), avgLatencyMs ~16796
- t120: mem::summarize metrics unchanged (10048 success / 45192 failure / ~4472ms)
- Command exit code 0; duration 120460ms; auto-approved by saved "always" approval despite -c script flag

## Concepts
- agentmemory health endpoint
- circuit breaker state
- function metrics instrumentation
- mem::compress
- mem::summarize
- memory compression pipeline
- polling observability

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
