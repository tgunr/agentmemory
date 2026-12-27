---
type: CommandRun
title: Force semantic tier consolidation returns circuit_breaker_open
description: Direct REST call to agentmemory consolidate-pipeline endpoint
resource: agentmemory://observation/obs_mrtph4vo_64eec637e304
tags: ["circuit breaker", "memory consolidation", "semantic tier", "commandrun"]
timestamp: 2026-07-20T20:57:22.160936+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A forced semantic-tier consolidation was attempted directly against the REST API with force=true. The request succeeded at the transport level, but the semantic tier reported circuit_breaker_open, meaning the circuit breaker has tripped (likely from prior failures) and is preventing the consolidation from running. The overall response still reports success:true, so the error is isolated to the semantic tier.

## Facts
- Endpoint: POST http://127.0.0.1:3111/agentmemory/consolidate-pipeline
- Request body: {"tier":"semantic","force":true}
- Response: {"results":{"semantic":{"error":"circuit_breaker_open"}},"success":true}
- HTTP request succeeded (exit code 0) but semantic consolidation did not run
- Circuit breaker is open for the semantic tier, blocking forced consolidation

## Concepts
- circuit breaker
- memory consolidation
- semantic tier

_Importance: 5 · Confidence: 1_
