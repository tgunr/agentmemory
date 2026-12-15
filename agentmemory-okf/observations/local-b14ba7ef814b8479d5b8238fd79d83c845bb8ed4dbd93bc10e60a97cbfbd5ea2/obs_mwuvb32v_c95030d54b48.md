---
type: CommandRun
title: Check AgentMemory System Status
description: Querying local agentmemory service via curl
resource: agentmemory://observation/obs_mwuvb32v_c95030d54b48
tags: ["circuit breaker pattern", "agentmemory status", "auto compression", "commandrun"]
timestamp: 2026-11-24T15:46:55.447055+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The system status was verified by querying the local agentmemory API. All core components, including the provider route, circuit breaker, and background worker, are functioning correctly.

## Facts
- Provider route is configured to 'openai · kilo-auto/small · api.kilo.ai'
- Circuit breaker state is 'closed'
- Auto-compression (AGENTMEMORY_AUTO_COMPRESS) is enabled
- Worker process 'dist/index.mjs' is currently UP

## Concepts
- circuit breaker pattern
- agentmemory status
- auto compression

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
