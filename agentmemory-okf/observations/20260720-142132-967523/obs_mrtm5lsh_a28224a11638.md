---
type: CommandRun
title: Check agentmemory live ports and REST auth
description: Local agentmemory services are running and require a secret
resource: agentmemory://observation/obs_mrtm5lsh_a28224a11638
tags: ["agentmemory", "REST authentication", "local service ports", "commandrun"]
timestamp: 2026-07-20T19:24:25.347921+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

The command checked which agentmemory-related processes and ports are active, then tested an unauthenticated REST sessions request. The services are running locally, but REST access requires the configured agentmemory secret.

## Facts
- iii process PID 63076 listens on 127.0.0.1:3111, 127.0.0.1:3112, and *:49134
- node process PID 63078 listens on 127.0.0.1:3113
- GET http://localhost:3111/agentmemory/sessions without authentication returned {"error":"unauthorized"}
- /Users/davec/.agentmemory/.env has AGENTMEMORY_SECRET set to a redacted value

## Concepts
- agentmemory
- REST authentication
- local service ports

## Files
- `/Users/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
