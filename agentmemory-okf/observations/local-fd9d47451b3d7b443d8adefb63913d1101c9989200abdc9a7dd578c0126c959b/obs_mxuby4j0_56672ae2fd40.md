---
type: CommandRun
title: AgentMemory LAN search and health check via curl
description: Terminal command tested search and health endpoints on 10.1.2.1:3111
resource: agentmemory://observation/obs_mxuby4j0_56672ae2fd40
tags: ["LAN API testing", "curl HTTP requests", "AgentMemory search endpoint", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-19T11:24:40.428984+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command verified AgentMemory API connectivity over LAN by reading the secret from the local .env file and making authenticated curl requests to the search and health endpoints at 10.1.2.1:3111. Both endpoints returned HTTP 200, confirming the service is reachable and responsive. The search query "dxf visual search" completed in approximately 1.4 seconds.

## Facts
- Executed terminal command loading AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env
- Search endpoint POST to http://10.1.2.1:3111/agentmemory/search with query "dxf visual search", limit 3 returned HTTP 200 in 1.401939s
- Health endpoint GET to http://10.1.2.1:3111/agentmemory/health returned HTTP 200 in 2.126770s
- Both requests used Authorization: Bearer $SECRET header and completed with exit code 0
- Command duration was 3963ms with no errors

## Concepts
- LAN API testing
- curl HTTP requests
- AgentMemory search endpoint
- Bearer token authentication

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
