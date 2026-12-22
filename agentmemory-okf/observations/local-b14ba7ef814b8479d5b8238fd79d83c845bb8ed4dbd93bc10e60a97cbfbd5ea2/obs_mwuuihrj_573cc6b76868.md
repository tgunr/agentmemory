---
type: FileRead
title: Read CircuitBreaker TypeScript implementation
description: post_tool_call hook output for read_file on circuit-breaker.ts
resource: agentmemory://observation/obs_mwuuihrj_573cc6b76868
tags: ["Circuit breaker pattern", "TypeScript", "故障容错 / fault tolerance", "fileread"]
timestamp: 2026-11-24T15:24:41.455381+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A read_file tool call successfully retrieved the CircuitBreaker source file. The file contains a TypeScript fault-tolerance pattern with three breaker states, configurable failure windows, and recovery timeouts. This is a core resilience component in the agentmemory provider layer.

## Facts
- File path: /Users/davec/MCP_Local/agentmemory/src/providers/circuit-breaker.ts
- Tool: read_file, status: ok, duration: 33ms, 87 lines, 2455 bytes
- CircuitBreaker class implements closed, open, and half-open states
- Default options: failureThreshold=3, failureWindowMs=60000, recoveryTimeoutMs=30000
- Exposes isAllowed getter, recordSuccess(), recordFailure(), and getState() methods
- Imports CircuitBreakerState type from ../types.js

## Concepts
- Circuit breaker pattern
- TypeScript
- 故障容错 / fault tolerance

## Files
- `/Users/davec/MCP_Local/agentmemory/src/providers/circuit-breaker.ts`

_Importance: 5 · Confidence: 1_
