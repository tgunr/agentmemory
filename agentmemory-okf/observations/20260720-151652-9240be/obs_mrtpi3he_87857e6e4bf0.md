---
type: FileRead
title: CircuitBreaker implementation in providers
description: Three-state circuit breaker (closed/open/half-open) with configurable thresholds
resource: agentmemory://observation/obs_mrtpi3he_87857e6e4bf0
tags: ["Circuit breaker", "Resilience pattern", "Provider fault tolerance", "fileread"]
timestamp: 2026-07-20T20:58:07.007431+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the full CircuitBreaker class used by providers. It implements a standard three-state circuit breaker with configurable failure threshold, sliding failure window, and recovery timeout, exposing isAllowed, recordSuccess, recordFailure, and getState.

## Facts
- File: /Volumes/AI/agentmemory/src/providers/circuit-breaker.ts (82 lines)
- Exports CircuitBreaker class with states closed, open, half-open
- Constructor options: failureThreshold (default 3), failureWindowMs (default 60000), recoveryTimeoutMs (default 30000), all validated via positiveFinite
- isAllowed getter returns true in closed/half-open; in open, transitions to half-open after recoveryTimeoutMs elapses
- recordSuccess resets state to closed when half-open
- recordFailure: half-open failure reopens; closed increments failures within failureWindowMs, opens when reaching threshold
- getState returns CircuitBreakerState with state, failures, lastFailureAt, openedAt

## Concepts
- Circuit breaker
- Resilience pattern
- Provider fault tolerance

## Files
- `/Volumes/AI/agentmemory/src/providers/circuit-breaker.ts`

_Importance: 5 · Confidence: 1_
