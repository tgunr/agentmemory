---
type: FileRead
title: Read resilient.ts provider wrapper
description: post_tool_call hook output for read_file on agentmemory resilient provider
resource: agentmemory://observation/obs_mwuuhhuc_82d5906415c8
tags: ["Circuit breaker pattern", "Memory provider decorator", "Error filtering / payload rejection handling", "TypeScript", "fileread"]
timestamp: 2026-11-24T15:23:54.900043+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

The agent read resilient.ts, which implements a ResilientProvider decorator that wraps a MemoryProvider with a CircuitBreaker. Payload rejections (HTTP 400 errors containing content_filter or ResponsibleAIPolicyViolation) are caught but excluded from circuit breaker failure counting, preserving availability despite content-filter errors. This matters because it defines the resilience layer for memory compression/summarization calls in the agent memory system.

## Facts
- Read file /Users/davec/MCP_Local/agentmemory/src/providers/resilient.ts (47 lines, 1442 bytes, not truncated)
- File defines ResilientProvider class implementing MemoryProvider, wrapping an inner MemoryProvider with a CircuitBreaker
- isPayloadRejection() matches errors with HTTP 400 status containing content_filter or ResponsibleAIPolicyViolation so they do not trip the circuit breaker
- Exposes compress(), summarize(), and circuitState getter delegating to the inner provider and breaker state
- Read succeeded with no error, duration 52 ms

## Concepts
- Circuit breaker pattern
- Memory provider decorator
- Error filtering / payload rejection handling
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/resilient.ts`

_Importance: 3 · Confidence: 1_
