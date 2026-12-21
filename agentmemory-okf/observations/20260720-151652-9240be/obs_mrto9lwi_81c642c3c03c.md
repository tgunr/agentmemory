---
type: CommandRun
title: Agent memory health circuit breaker half-open
description: Checked /agentmemory/health on http://localhost:3113 and observed circuit breaker state half-open.
resource: agentmemory://observation/obs_mrto9lwi_81c642c3c03c
tags: ["circuit breaker", "agent memory health", "HTTP health endpoint", "half-open state", "commandrun"]
timestamp: 2026-07-20T20:23:31.358573+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A terminal health check against the local agent memory service returned circuit breaker metrics showing 10 failures and a half-open state. The last failure and breaker opening timestamps are identical at 1784578973912. This suggests the circuit breaker is attempting recovery after repeated failures.

## Facts
- Health check target was http://localhost:3113 with endpoint /agentmemory/health using curl --max-time 6.
- The command included a fallback to /health if the primary health request failed.
- Circuit breaker report showed failures: 10.
- lastFailureAt and openedAt were both 1784578973912.
- Circuit breaker state was half-open.
- Terminal command exit_code was 0.

## Concepts
- circuit breaker
- agent memory health
- HTTP health endpoint
- half-open state

_Importance: 3 · Confidence: 1_
