---
type: Search
title: CircuitBreaker usage and consolidation pipeline interval check
description: Investigating breaker reset logic and periodic auto-consolidation
resource: agentmemory://observation/obs_mrtpk3sb_632b1ab90f6a
tags: ["circuit breaker", "resilient provider", "consolidation pipeline", "search"]
timestamp: 2026-07-20T20:59:40.711602+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

Searched the codebase to locate where CircuitBreaker is constructed and how failures are recorded. The breaker lives in resilient.ts and delegates to circuit-breaker.ts. The consolidation pipeline does not appear to schedule periodic auto-consolidation via setInterval.

## Facts
- CircuitBreaker instantiated in /Volumes/AI/agentmemory/src/providers/resilient.ts at line 5
- resilient.ts uses breaker.isAllowed, recordFailure, and getState
- CircuitBreaker implementation at /Volumes/AI/agentmemory/src/providers/circuit-breaker.ts with isAllowed, recordFailure, getState methods
- No CONSOLIDATION_INTERVAL_MS, setInterval, or consolidate-pipeline interval found in consolidation-pipeline.ts

## Concepts
- circuit breaker
- resilient provider
- consolidation pipeline

## Files
- `/Volumes/AI/agentmemory/src/providers/resilient.ts`
- `/Volumes/AI/agentmemory/src/providers/circuit-breaker.ts`
- `/Volumes/AI/agentmemory/src/functions/consolidation-pipeline.ts`

_Importance: 4 · Confidence: 1_
