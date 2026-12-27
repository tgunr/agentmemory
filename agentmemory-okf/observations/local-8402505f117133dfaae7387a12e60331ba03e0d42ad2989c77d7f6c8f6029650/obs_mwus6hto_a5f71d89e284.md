---
type: FileRead
title: Read resilient memory provider wrapper
description: Terminal cat of ~/MCP_Local/agentmemory/src/providers/resilient.ts
resource: agentmemory://observation/obs_mwus6hto_a5f71d89e284
tags: ["circuit breaker pattern", "memory provider abstraction", "TypeScript", "payload rejection detection", "ResilientProvider", "fileread"]
timestamp: 2026-11-24T14:19:22.428268+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A terminal command read the resilient memory provider wrapper in the agentmemory project. The implementation shows a circuit-breaker wrapper that delegates compress and summarize calls to an inner provider while excluding payload/filter rejections from breaker failures. This clarifies how error handling and resilience behavior are implemented for memory providers.

## Facts
- Terminal command cat ~/MCP_Local/agentmemory/src/providers/resilient.ts exited 0 in 75 ms with no error.
- The file imports MemoryProvider and CircuitBreakerState from ../types.js and CircuitBreaker from ./circuit-breaker.js.
- It defines isPayloadRejection(err), which returns true only when the error message matches both REJECTED_STATUS and FILTER_CODE.
- REJECTED_STATUS is the regex /^[^{]*\(400\)/ and FILTER_CODE is the regex /content_filter|ResponsibleAIPolicyViolation/.
- ResilientProvider implements MemoryProvider, wraps an inner MemoryProvider, and sets its name to resilient(${inner.name}).
- The private call helper checks breaker.isAllowed, throws circuit_breaker_open when the breaker is open, records success on success, and records failure only when the error is not a payload rejection before rethrowing.
- compress and summarize delegate to the inner provider through the same call helper, and circuitState returns breaker.getState().

## Concepts
- circuit breaker pattern
- memory provider abstraction
- TypeScript
- payload rejection detection
- ResilientProvider

## Files
- `~/MCP_Local/agentmemory/src/providers/resilient.ts`

_Importance: 3 · Confidence: 1_
