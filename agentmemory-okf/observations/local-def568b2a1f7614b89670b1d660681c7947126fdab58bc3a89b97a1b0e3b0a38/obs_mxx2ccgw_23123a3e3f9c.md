---
type: CommandRun
title: AgentMemory health check via terminal curl
description: Cron task verified service health on localhost:3111
resource: agentmemory://observation/obs_mxx2ccgw_23123a3e3f9c
tags: ["health check API", "AgentMemory service monitoring", "circuit breaker pattern", "cron task automation", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-21T09:19:06.272359+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to verify AgentMemory service health by reading the API secret from ~/.agentmemory/.env and calling the /health and /export endpoints on localhost port 3111. The service responded with HTTP 200 and reported healthy status, with circuit breakers closed, low event loop lag, and OK KV connectivity. Function metrics show extensive usage of mem::compress and mem::summarize with notable failure counts.

## Facts
- Terminal command read AGENTMEMORY_SECRET from ~/.agentmemory/.env and called health and export endpoints on http://127.0.0.1:3111/agentmemory/
- Health endpoint returned HTTP 200 OK with service status "healthy"
- Circuit breaker state is closed with 0 failures
- mem::compress metrics: 123,724 total calls, 52,274 success, 71,450 failures, avg latency 16,444ms
- mem::summarize metrics: 55,726 total calls, 10,475 success, 45,251 failures, avg latency 4,523ms
- Uptime 124,198 seconds; event loop lag 0.375ms; KV connectivity ok at 7.28ms latency
- Two workers connected: agentmemory (node v0.25.1) and compose (rust v0.25.1)
- Command duration 33,611ms; task ID cron:9dfd463ca7d0:f7aa87c37d14493da97a31b2f1c71f6c

## Concepts
- health check API
- AgentMemory service monitoring
- circuit breaker pattern
- cron task automation
- Bearer token authentication

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
