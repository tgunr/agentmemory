---
type: FileRead
title: Read resilient provider implementation
description: src/providers/resilient.ts
resource: agentmemory://observation/obs_mrtpk4n6_129d8f9c7106
tags: ["circuit breaker", "resilient provider", "MemoryProvider", "fileread"]
timestamp: 2026-07-20T20:59:41.822482+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 2
confidence: 1
---
# Summary

Read the resilient provider source to understand how circuit breaker protection is applied around compress/summarize calls. The implementation wraps any MemoryProvider, gating calls through a CircuitBreaker and tracking success/failure.

## Facts
- ResilientProvider implements MemoryProvider and wraps an inner provider with a CircuitBreaker.
- Private call() method checks breaker.isAllowed, records success on completion, records failure on error, and rethrows.
- Exposes compress() and summarize() delegating to inner via call().
- Exposes circuitState getter returning CircuitBreakerState.
- File is 37 lines, 1085 bytes, not truncated.

## Concepts
- circuit breaker
- resilient provider
- MemoryProvider

## Files
- `/Volumes/AI/agentmemory/src/providers/resilient.ts`

_Importance: 2 · Confidence: 1_
