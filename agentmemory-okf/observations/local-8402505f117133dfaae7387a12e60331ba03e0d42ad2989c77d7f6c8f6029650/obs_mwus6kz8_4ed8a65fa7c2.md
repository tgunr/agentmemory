---
type: FileRead
title: Read circuit-breaker.ts implementation
description: Agentmemory provider circuit breaker source
resource: agentmemory://observation/obs_mwus6kz8_4ed8a65fa7c2
tags: ["circuit breaker", "failure threshold", "half-open recovery", "sliding window", "fileread"]
timestamp: 2026-11-24T14:19:26.516123+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

Read the circuit breaker implementation used by agentmemory providers. It tracks failures within a sliding window, opens after a threshold, and allows half-open recovery after a timeout, with getState reporting recovery status without side effects.

## Facts
- File path: ~/MCP_Local/agentmemory/src/providers/circuit-breaker.ts
- Implements CircuitBreaker class with closed/open/half-open states
- Defaults: failureThreshold 3, failureWindowMs 60000, recoveryTimeoutMs 30000
- isAllowed transitions open to half-open after recoveryTimeoutMs
- recordFailure resets failure count if last failure outside failureWindowMs
- getState reports recoveryDue as half-open without mutating state
- Exports CircuitBreakerState type from ../types.js

## Concepts
- circuit breaker
- failure threshold
- half-open recovery
- sliding window

## Files
- `~/MCP_Local/agentmemory/src/providers/circuit-breaker.ts`

_Importance: 2 · Confidence: 1_
