---
type: CommandRun
title: AgentMemory Health and Session Probe
description: Diagnostic check of the AgentMemory service and viewer
resource: agentmemory://observation/obs_muyg4gs6_5e7fb9d7a00d
tags: ["health check", "circuit breaker", "session management", "Bearer authentication", "service discovery", "commandrun"]
timestamp: 2026-10-07T18:33:32.403084+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 4
confidence: 1
---
# Summary

The agent performed a diagnostic probe of the AgentMemory system using authenticated curl requests. It verified service health, checked session volume, inspected circuit breaker status, and confirmed the availability of the viewer service.

## Facts
- AgentMemory service is running on port 3111 with Bearer token authentication.
- Service status is 'ok' with a vector size of 2049.
- Current session count is 3094.
- Circuit breaker state is 'closed' with 1 recorded failure.
- Viewer service is running on port 3113 (PID 10341).
- Auth-less access to /health returns 401 Unauthorized.

## Concepts
- health check
- circuit breaker
- session management
- Bearer authentication
- service discovery

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
