---
type: CommandRun
title: Probe AgentMemory backend API on port 3111
description: Terminal command testing API endpoints and AGENTMEMORY_SECRET configuration
resource: agentmemory://observation/obs_mtf431sd_402ff28eaa0c
tags: ["AgentMemory backend API", "HTTP endpoint probing", "environment variable configuration", ".env file", "commandrun"]
timestamp: 2026-08-30T01:09:11.241760+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A diagnostic command probed the AgentMemory backend API on localhost:3111 and checked for AGENTMEMORY_SECRET configuration. Most endpoints returned empty responses, /docs returned 404, and no secret was found in environment or the default .env file, suggesting the backend service may not be running or properly configured.

## Facts
- GET / on localhost:3111 returned empty response
- GET /api on localhost:3111 returned empty response
- GET /docs returned HTTP 404
- GET /openapi.json returned empty response
- AGENTMEMORY_SECRET not found in shell environment
- AGENTMEMORY_SECRET not found in /Users/davec/.hermes/profiles/default/.env
- Command exit code was 0 with no error

## Concepts
- AgentMemory backend API
- HTTP endpoint probing
- environment variable configuration
- .env file

## Files
- `/Users/davec/.hermes/profiles/default/.env`

_Importance: 4 · Confidence: 1_
