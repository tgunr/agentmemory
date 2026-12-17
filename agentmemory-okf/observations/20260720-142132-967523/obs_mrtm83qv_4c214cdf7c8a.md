---
type: discovery
title: Accessed agentmemory viewer dashboard
description: Local dashboard inspection of agent memory and system metrics
resource: agentmemory://observation/obs_mrtm83qv_4c214cdf7c8a
tags: ["agent memory visualization", "system observability", "OpenTelemetry metrics", "circuit breaker pattern", "graph database metrics", "discovery"]
timestamp: 2026-07-20T19:26:21.938826+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

The user navigated to the agentmemory viewer dashboard to inspect the real-time state of the memory system. The dashboard provides visibility into sessions, graph nodes, function metrics (OTEL), and system resource utilization.

## Facts
- URL: http://localhost:3113/#dashboard
- System status: Healthy, circuit breaker in HALF-OPEN state with 19 failures
- Memory usage: Heap 49/60 MB, RSS 103 MB
- Metrics: 113 total sessions (3 active), 569 graph nodes, 587 edges
- Function performance: mem::compress has 2115 calls with 92% success rate
- Recent activity includes mem::profile and mem::graph-extract operations

## Concepts
- agent memory visualization
- system observability
- OpenTelemetry metrics
- circuit breaker pattern
- graph database metrics

## Files
- `http://localhost:3113/`

_Importance: 3 · Confidence: 1_
