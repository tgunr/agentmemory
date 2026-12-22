---
type: CommandRun
title: AgentMemory health/sessions curl check returned 401 Unauthorized
description: POST tool call observation for terminal tool on device "user"
resource: agentmemory://observation/obs_mxubu7vp_7038c793cbbf
tags: ["Bearer token authentication", "HTTP 401 Unauthorized", ".env file loading", "curl health check", "commandrun"]
timestamp: 2026-12-19T11:21:38.149856+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A shell command tried to load an API secret from /home/davec/.agentmemory/.env and use it to authenticate curl requests to the AgentMemory service on 10.1.2.1:3111. The env file was absent, so both the health and sessions endpoints responded with 401 Unauthorized, confirming the service requires a valid Bearer token that was not available.

## Facts
- Command attempted to read AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env, but grep failed: file does not exist
- Because the .env file was missing, the SECRET variable was empty and the Authorization Bearer header carried no valid token
- GET http://10.1.2.1:3111/agentmemory/health returned HTTP 401 in 0.434455s
- GET http://10.1.2.1:3111/agentmemory/sessions returned HTTP 401 in 0.089695s
- Terminal tool exit code was 0 with no tool-level error; duration was 830ms

## Concepts
- Bearer token authentication
- HTTP 401 Unauthorized
- .env file loading
- curl health check

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
