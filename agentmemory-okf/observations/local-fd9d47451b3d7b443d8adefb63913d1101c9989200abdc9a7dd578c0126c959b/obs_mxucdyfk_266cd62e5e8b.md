---
type: CommandRun
title: AgentMemory API health check on port 3111
description: Verified listening ports and authenticated endpoint responses after 45s delay
resource: agentmemory://observation/obs_mxucdyfk_266cd62e5e8b
tags: ["API health check", "Bearer token authentication", "port listening verification", "AgentMemory service", "commandrun"]
timestamp: 2026-12-19T11:36:59.024509+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command verified the AgentMemory service by checking listening ports and hitting livez, search, and sessions endpoints with Bearer token auth. All endpoints returned HTTP 200, confirming the API is healthy and reachable at 10.1.2.1:3111. Port 3111 listens on all interfaces while 49134 is localhost-only; 3113 is not active.

## Facts
- Command ran for 48896ms with exit code 0 and no error
- ss showed ports 3111 (0.0.0.0) and 49134 (127.0.0.1) listening; port 3113 not listening
- AGENTMEMORY_SECRET read from /home/davec/.agentmemory/.env
- GET /agentmemory/livez returned HTTP 200
- POST /agentmemory/search with query dxf limit 1 returned HTTP 200 in 0.329213s
- GET /agentmemory/sessions returned HTTP 200 in 3.149373s
- All requests used Authorization: Bearer $SECRET header to http://10.1.2.1:3111

## Concepts
- API health check
- Bearer token authentication
- port listening verification
- AgentMemory service

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
