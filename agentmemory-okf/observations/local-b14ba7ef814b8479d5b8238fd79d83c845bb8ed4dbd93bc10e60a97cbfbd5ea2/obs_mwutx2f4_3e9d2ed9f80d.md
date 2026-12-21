---
type: Search
title: Search found circuit breaker references across telemetry, status, and triggers modules
description: search_files matched circuit_breaker|circuitBreaker|ResilientProvider in agentmemory/src *.ts files
resource: agentmemory://observation/obs_mwutx2f4_3e9d2ed9f80d
tags: ["circuit breaker pattern", "resilient provider", "TypeScript", "search"]
timestamp: 2026-11-24T15:08:01.792636+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A file search for circuit breaker and resilient provider patterns found 10 matches across 3 TypeScript source files. Circuit breaker state tracking and failure handling are concentrated in functions/status.ts, while telemetry/setup.ts exposes circuitBreakerOpen as a counter metric and triggers/viewer-streams.ts consumes ResilientProvider as an optional provider type.

## Facts
- Total 10 matches across 3 TypeScript files under /Users/davec/MCP_Local/agentmemory/src
- telemetry/setup.ts line 29: circuitBreakerOpen Counter; line 73: tag pair ["circuitBreakerOpen", "circuit_breaker.open"]
- functions/status.ts lines 60 and 122: circuitBreaker type with state/failures; line 278 open-state check; line 282 pause message; lines 530 and 876: provider circuitBreaker report
- triggers/viewer-streams.ts line 17: imports ResilientProvider; line 67: uses as optional provider type
- Search pattern covered circuit_breaker, circuitBreaker, and ResilientProvider identifiers

## Concepts
- circuit breaker pattern
- resilient provider
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/telemetry/setup.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/status.ts`
- `/Users/davec/MCP_Local/agentmemory/src/triggers/viewer-streams.ts`

_Importance: 5 · Confidence: 1_
