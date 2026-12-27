---
type: discovery
title: AgentMemory service health check: circuit breaker open
description: Service running but degraded; summarize latency 21.8s
resource: agentmemory://observation/obs_mrtph03p_ff60b8968431
tags: ["circuit breaker", "service health monitoring", "latency degradation", "discovery"]
timestamp: 2026-07-20T20:57:15.970198+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

The agentmemory service is running and reachable on port 3113, but its circuit breaker is open with 3 failures, indicating a degraded state. The summarize function shows high latency (21.8s average) despite zero recorded failures, suggesting slow but not failing operations. This warrants investigation into what caused the breaker to trip.

## Facts
- Service com.github.agentmemory running with PID 32301, exit status 0
- Port 3113 responding after 1 second
- Circuit breaker state: open, 3 failures recorded
- mem::summarize avg latency 21.8s, failure count 0
- mem::consolidate-pipeline not present in filtered functionMetrics output

## Concepts
- circuit breaker
- service health monitoring
- latency degradation

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
