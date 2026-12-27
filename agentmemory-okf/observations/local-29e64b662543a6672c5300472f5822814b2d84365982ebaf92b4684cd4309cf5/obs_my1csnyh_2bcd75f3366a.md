---
type: CommandRun
title: Agent memory session fetch timed out on localhost:3111
description: post_tool_call hook, terminal tool, exit code 28
resource: agentmemory://observation/obs_my1csnyh_2bcd75f3366a
tags: ["terminal command timeout", "agent memory API", "localhost HTTP service health", "curl Bearer authentication", "commandrun"]
timestamp: 2026-12-24T09:22:48.521553+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

A scheduled task attempted to fetch agent memory sessions from a local service on port 3111 using curl with a 150-second max timeout. The request received no response (http=000, size=0) and exited with code 28, indicating the agent memory service was unreachable or hung during the 150322 ms window.

## Facts
- Terminal command timed out after 150 seconds (curl -m 150), exit code 28 "Operation timed out"
- Command read AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env then called http://127.0.0.1:3111/agentmemory/sessions with Bearer auth
- Result: http=000, t=150.002900, size=0 — no HTTP response received, zero bytes downloaded
- task_id: cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a; tool_call_id: call_192f51be0f149d29377e77b5
- Total duration_ms: 150322; status: error; is_error: true

## Concepts
- terminal command timeout
- agent memory API
- localhost HTTP service health
- curl Bearer authentication

## Files
- `/home/davec/.agentmemory/.env`
- `/tmp/am_sessions.json`

_Importance: 4 · Confidence: 1_
