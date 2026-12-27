---
type: CommandRun
title: AgentMemory circuit breaker status check
description: Queried localhost:3111/agentmemory/status with Bearer auth from AGENTMEMORY_SECRET
resource: agentmemory://observation/obs_mwuushjc_2b0102704307
tags: ["circuit breaker", "agentmemory", "bearer auth", "health check", "localhost API", "commandrun"]
timestamp: 2026-11-24T15:32:27.720901+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A terminal command checked the AgentMemory service status by calling the localhost:3111 status endpoint with Bearer authentication. The JSON response revealed the provider circuit breaker is in "open" state with 2 failures, meaning the service is currently tripped and blocking requests. This is a diagnostic observation of service health, not a configuration change.

## Facts
- Circuit breaker state: open
- Circuit breaker failures: 2
- Circuit breaker openedAt: 1795534328129
- Command duration: 10596ms
- Exit code: 0, no error
- Auth: Bearer token extracted from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Endpoint: http://localhost:3111/agentmemory/status

## Concepts
- circuit breaker
- agentmemory
- bearer auth
- health check
- localhost API

## Files
- `~/.agentmemory/.env`
- `http://localhost:3111/agentmemory/status`

_Importance: 5 · Confidence: 1_
