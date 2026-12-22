---
type: CommandRun
title: AgentMemory endpoint health check against local service
description: Terminal curl check of sessions, audit, profile, patterns endpoints
resource: agentmemory://observation/obs_mxuc041h_67ea3b72e8e8
tags: ["HTTP health check", "Bearer token authentication", "AgentMemory API", "endpoint timeout", "commandrun"]
timestamp: 2026-12-19T11:26:13.109332+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command checked four AgentMemory API endpoints using Bearer auth loaded from a local .env file. The sessions and audit endpoints hung and timed out at 15 seconds each, dominating the 30.6s duration, while profile returned 400 Bad Request and patterns returned 405 Method Not Allowed quickly. This suggests the local AgentMemory service is partially unresponsive or misconfigured.

## Facts
- Command queried http://10.1.2.1:3111/agentmemory/{sessions,audit,profile,patterns} with Bearer token from /home/davec/.agentmemory/.env
- sessions endpoint: 000 status, timed out at 15.002s
- audit endpoint: 000 status, timed out at 15.003s
- profile endpoint: 400 status in 0.012s
- patterns endpoint: 405 status in 0.001s
- Total duration 30568ms, exit code 0, no error

## Concepts
- HTTP health check
- Bearer token authentication
- AgentMemory API
- endpoint timeout

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
