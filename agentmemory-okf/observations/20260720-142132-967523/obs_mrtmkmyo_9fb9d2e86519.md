---
type: CommandRun
title: AgentMemory service kickstart and sessions verification
description: Ran launchctl kickstart then queried localhost sessions endpoint
resource: agentmemory://observation/obs_mrtmkmyo_9fb9d2e86519
tags: ["launchctl kickstart", "AgentMemory API sessions endpoint", "localhost port listening", "commandrun"]
timestamp: 2026-07-20T19:36:06.718275+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

The AgentMemory launchd service was kicked off successfully and began listening on ports 3111 and 3113 (node) plus 49134 (iii). A subsequent curl to the sessions endpoint returned HTTP 200 with 113 sessions, confirming the service is operational after restart.

## Facts
- launchctl kickstart -k gui/501/com.github.agentmemory exited with code 0
- Ports listening: process iii on 127.0.0.1:3111 and *:49134, node on 127.0.0.1:3113
- GET http://localhost:3111/agentmemory/sessions returned HTTP 200, 88397 bytes, 0.012316s
- Response contained 113 sessions
- Command ran as user davec on macOS, timeout 60s, exit_code 0

## Concepts
- launchctl kickstart
- AgentMemory API sessions endpoint
- localhost port listening

## Files
- `/tmp/after2.json`
- `/Users/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
