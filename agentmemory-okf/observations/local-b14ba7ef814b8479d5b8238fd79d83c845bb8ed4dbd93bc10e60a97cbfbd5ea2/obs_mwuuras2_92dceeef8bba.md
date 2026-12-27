---
type: CommandRun
title: Check AgentMemory circuit breaker status via terminal
description: localhost:3111/agentmemory/status
resource: agentmemory://observation/obs_mwuuras2_92dceeef8bba
tags: ["circuit breaker", "AgentMemory status endpoint", "HTTP Bearer authentication", "commandrun"]
timestamp: 2026-11-24T15:31:32.306956+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command queried the AgentMemory status endpoint on localhost:3111 using bearer authentication from ~/.agentmemory/.env. The response revealed the circuit breaker is in half-open state with 2 failures, having been open for approximately 50.8 seconds. This diagnostic confirms the service's resilience state after a prior failure window.

## Facts
- Circuit breaker state: half-open
- Circuit breaker failures: 2
- openedAt: 1795534241436; ms since opened: 50809
- Auth: Bearer token from AGENTMEMORY_SECRET in ~/.agentmemory/.env
- Command completed successfully in 12262ms with exit code 0

## Concepts
- circuit breaker
- AgentMemory status endpoint
- HTTP Bearer authentication

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
