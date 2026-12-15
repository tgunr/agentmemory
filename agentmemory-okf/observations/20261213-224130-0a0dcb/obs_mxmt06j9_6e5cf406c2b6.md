---
type: decision
title: Root cause analysis: AgentMemory 401 INVALID_TOKEN error
description: Diagnosing AgentMemory compression failures via expired JWT
resource: agentmemory://observation/obs_mxmt06j9_6e5cf406c2b6
tags: ["JWT authentication", "circuit breaker pattern", "macOS LaunchAgent", "401 Unauthorized", "environment variable management", "decision"]
timestamp: 2026-12-14T05:00:00.405039+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 7
confidence: 1
---
# Summary

Identified that AgentMemory's summary failures are caused by an expired JWT in its environment configuration. Provided a specific remediation path involving environment file synchronization and LaunchAgent restart to resolve the 401 errors and circuit breaker trips.

## Facts
- Error 'Summarize failed' -> 'OpenAI API error (401): INVALID_TOKEN' indicates a stale JWT in ~/.agentmemory/.env
- The OPENAI_API_KEY in AgentMemory is likely an expired version of the working KILO_API_KEY found in ~/.hermes/.env
- Fix involves replacing OPENAI_API_KEY in ~/.agentmemory/.env with the working Kilo key and restarting the macOS LaunchAgent via 'launchctl kickstart -k gui/501/com.github.agentmemory'
- Health check metrics like failureCount/circuitBreaker state are unreliable for verification as they may be cumulative

## Concepts
- JWT authentication
- circuit breaker pattern
- macOS LaunchAgent
- 401 Unauthorized
- environment variable management

## Files
- `~/.agentmemory/.env`
- `~/.hermes/.env`

_Importance: 7 · Confidence: 1_
