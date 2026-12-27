---
type: CommandRun
title: AgentMemory local API session query and process check
description: post_tool_call hook observing running agentmemory http process and fetched sessions
resource: agentmemory://observation/obs_my2s9tyl_b512c87b91e5
tags: ["agentmemory", "local API session management", "process monitoring", "bearer token authentication", "commandrun"]
timestamp: 2026-12-25T09:23:49.869045+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A post_tool_call terminal command inspected a long-running agentmemory HTTP process and fetched up to 500 sessions from the local agentmemory API on port 3111. The request succeeded quickly, returning active session records for projects under both Linux and macOS home directories, confirming the local agentmemory service is operational and tracking observations.

## Facts
- Terminal command checked PID 2060549 (agentmemory http binary) running for 5-10:35:39 with RSS 168860 KB
- Command queried http://127.0.0.1:3111/agentmemory/sessions?limit=500 with Bearer token from /home/davec/.agentmemory/.env
- API returned HTTP=200, size=828734 bytes, time=0.814860s
- Two sessions visible: local-d112adc5... at /home/davec/.hermes (active, 1 observation) and local-bbff4df0... at /Users/davec/.hermes (3 observations)
- Response saved to /tmp/am_sess.json; nextCursor present indicating more sessions available

## Concepts
- agentmemory
- local API session management
- process monitoring
- bearer token authentication

## Files
- `/home/davec/data/agentmemory/compose-state/packages/http-0.22.8-x86_64-unknown-linux-gnu-f7959f90392338251e9a087b2bc004d9a53204ec7b08e9d913f8e29f0efb4569/http`
- `/home/davec/.agentmemory/.env`
- `/tmp/am_sess.json`

_Importance: 5 · Confidence: 1_
