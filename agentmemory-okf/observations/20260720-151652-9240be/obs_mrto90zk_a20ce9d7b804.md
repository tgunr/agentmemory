---
type: Search
title: Circuit breaker pattern found across 11 source files
description: search_files for circuit-related terms in /Volumes/AI/agentmemory/src
resource: agentmemory://observation/obs_mrto90zk_a20ce9d7b804
tags: ["Circuit Breaker pattern", "ResilientProvider", "failureThreshold", "circuit_breaker_open", "search"]
timestamp: 2026-07-20T20:23:04.253546+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A search for circuit breaker related terms across the agentmemory source tree found 35 matches in 11 files. The core implementation lives in providers/circuit-breaker.ts with a configurable failureThreshold, and is consumed by ResilientProvider which throws "circuit_breaker_open" when the breaker is open. Telemetry, CLI, triggers, and viewer components all surface or reference circuit breaker state.

## Facts
- 35 total matches found across 11 files
- CircuitBreaker class defined in src/providers/circuit-breaker.ts with configurable failureThreshold option (default 3)
- CircuitBreakerState interface defined in src/types.ts line 220
- ResilientProvider in src/providers/resilient.ts imports CircuitBreaker, throws "circuit_breaker_open" when breaker is open, exposes circuitState getter
- Telemetry counter circuitBreakerOpen tracked in src/telemetry/setup.ts line 29
- CLI displays circuit state at src/cli.ts line 1417; viewer HTML renders circuit breaker UI at src/viewer/index.html lines 1414, 1442, 1580

## Concepts
- Circuit Breaker pattern
- ResilientProvider
- failureThreshold
- circuit_breaker_open

## Files
- `/Volumes/AI/agentmemory/src/providers/circuit-breaker.ts`
- `/Volumes/AI/agentmemory/src/types.ts`
- `/Volumes/AI/agentmemory/src/providers/resilient.ts`
- `/Volumes/AI/agentmemory/src/telemetry/setup.ts`
- `/Volumes/AI/agentmemory/src/cli.ts`
- `/Volumes/AI/agentmemory/src/viewer/index.html`
- `/Volumes/AI/agentmemory/src/triggers/api.ts`

_Importance: 5 · Confidence: 1_
