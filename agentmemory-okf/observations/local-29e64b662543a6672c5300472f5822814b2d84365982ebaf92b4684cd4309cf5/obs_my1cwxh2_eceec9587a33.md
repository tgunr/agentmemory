---
type: CommandRun
title: AgentMemory sessions API query via terminal
description: Queried local AgentMemory API for recent sessions
resource: agentmemory://observation/obs_my1cwxh2_eceec9587a33
tags: ["AgentMemory API", "Bearer token authentication", "terminal command execution", "session management", "commandrun"]
timestamp: 2026-12-24T09:26:07.478519+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A shell command loaded an API secret from a local .env file and queried the AgentMemory API running on localhost:3111, returning two active sessions in the /home/davec/.hermes project along with a pagination cursor. The request succeeded in 2352ms, indicating the local AgentMemory service is reachable and authenticated.

## Facts
- Terminal command extracted AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env and called http://127.0.0.1:3111/agentmemory/sessions?limit=2 with Bearer authorization
- Command completed successfully: exit code 0, duration 2352ms, no error
- Response returned 2 active sessions for project /home/davec/.hermes, started at 2026-12-24T09:05:50.921Z and 2026-12-24T09:25:37.534Z
- Task ID: cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a; tool_call_id: call_77a3984ee7f94e85b6c343b8

## Concepts
- AgentMemory API
- Bearer token authentication
- terminal command execution
- session management

## Files
- `/home/davec/.agentmemory/.env`
- `/home/davec/.hermes`

_Importance: 5 · Confidence: 1_
