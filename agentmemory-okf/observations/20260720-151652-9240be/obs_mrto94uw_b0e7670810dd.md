---
type: FileRead
title: Read CircuitBreaker provider implementation
description: Agentmemory TypeScript provider file defines a state-based circuit breaker
resource: agentmemory://observation/obs_mrto94uw_b0e7670810dd
tags: ["circuit breaker pattern", "TypeScript", "resilience", "provider integration", "fileread"]
timestamp: 2026-07-20T20:23:09.267149+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 2
confidence: 1
---
# Summary

The tool read the CircuitBreaker implementation used by the agentmemory provider. The class provides throttling behavior for failing operations with configurable thresholds and recovery timing. This is relevant for understanding resilience and failure handling in the provider stack.

## Facts
- File is /Volumes/AI/agentmemory/src/providers/circuit-breaker.ts and contains an exported CircuitBreaker class.
- CircuitBreaker states are closed, open, and half-open, initialized to closed.
- Constructor options are failureThreshold, failureWindowMs, and recoveryTimeoutMs, with defaults 3, 60000 ms, and 30000 ms respectively; failureThreshold is floored and clamped to at least 1.
- isAllowed permits calls when closed; while open it denies calls until recoveryTimeoutMs elapses, then transitions to half-open and permits calls.
- recordSuccess in half-open closes the breaker and resets failures, lastFailureAt, and openedAt; recordFailure in half-open reopens the breaker and updates openedAt.
- recordFailure increments failures, resets the failure count when the current time exceeds failureWindowMs since lastFailureAt, and opens the breaker when failures reach failureThreshold.
- getState returns state, failures, lastFailureAt, and openedAt for observability.

## Concepts
- circuit breaker pattern
- TypeScript
- resilience
- provider integration

## Files
- `/Volumes/AI/agentmemory/src/providers/circuit-breaker.ts`

_Importance: 2 · Confidence: 1_
