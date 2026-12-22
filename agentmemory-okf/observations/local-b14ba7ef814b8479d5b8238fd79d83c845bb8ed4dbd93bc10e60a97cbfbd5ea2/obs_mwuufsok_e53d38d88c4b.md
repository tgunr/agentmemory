---
type: CommandRun
title: Checked AgentMemory circuit breaker status via local API
description: Terminal curl to localhost:3111/agentmemory/status with bearer auth
resource: agentmemory://observation/obs_mwuufsok_e53d38d88c4b
tags: ["circuit breaker", "AgentMemory health check", "half-open state", "commandrun"]
timestamp: 2026-11-24T15:22:35.636855+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

A terminal command queried the local AgentMemory status endpoint to inspect the circuit breaker. The result shows the breaker is in half-open state with 2 recorded failures, indicating the service is recovering from prior errors. This operational check confirms the agent memory provider's resilience state.

## Facts
- Circuit breaker state: half-open
- Failure count: 2
- Endpoint: http://localhost:3111/agentmemory/status
- Auth secret loaded from ~/.agentmemory/.env (AGENTMEMORY_SECRET)
- Command duration: 17715 ms, exit code 0, no error

## Concepts
- circuit breaker
- AgentMemory health check
- half-open state

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
