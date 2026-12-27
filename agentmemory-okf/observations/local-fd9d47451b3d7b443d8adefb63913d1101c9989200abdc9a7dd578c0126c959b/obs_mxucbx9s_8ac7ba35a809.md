---
type: CommandRun
title: AgentMemory API health check and search test
description: Verified listening ports and endpoint responses on 10.1.2.1:3111
resource: agentmemory://observation/obs_mxucbx9s_8ac7ba35a809
tags: ["AgentMemory", "HTTP health check", "Bearer token authentication", "port listening", "API search", "commandrun"]
timestamp: 2026-12-19T11:35:24.208484+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command confirmed AgentMemory service ports are listening and both liveness and search endpoints return HTTP 200. The search endpoint responded quickly (~0.25s) using Bearer token authentication loaded from a local .env file.

## Facts
- Ports 3111, 3113, and 49134 are listening
- GET /agentmemory/livez returned HTTP 200
- POST /agentmemory/search with query "dxf" returned HTTP 200 in 0.246s
- Authentication used Bearer token from AGENTMEMORY_SECRET in /home/davec/.agentmemory/.env
- Command exit code 0, duration 549ms

## Concepts
- AgentMemory
- HTTP health check
- Bearer token authentication
- port listening
- API search

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
