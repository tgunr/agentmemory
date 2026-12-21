---
type: CommandRun
title: Agent memory API query attempt returns empty results
description: Local agent memory service at port 3111
resource: agentmemory://observation/obs_mrtoiqs1_8a2be0a3ff3f
tags: ["Agent Memory API", "REST API", "session summary", "Bearer token authentication", "local development server", "commandrun"]
timestamp: 2026-07-20T20:30:37.581349+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A shell command attempted to query the local Agent Memory API for session listings and a specific session summary (cb731076e754) using a Bearer token from ~/.agentmemory/.env. Both requests returned empty output and the command exited with code 1, indicating the service was likely unavailable or unreachable. The command was probing real summary data to size a prompt template.

## Facts
- Base URL: http://127.0.0.1:3111/agentmemory
- API secret loaded from /Users/davec/.agentmemory/.env
- Queried /agentmemory/session-list?limit=5
- Queried /agentmemory/session/cb731076e754
- Both curl requests returned empty output
- Command exited with code 1

## Concepts
- Agent Memory API
- REST API
- session summary
- Bearer token authentication
- local development server

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
