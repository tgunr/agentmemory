---
type: CommandRun
title: AgentMemory endpoint reachability check
description: Curl health checks to local and LAN AgentMemory HTTP endpoints
resource: agentmemory://observation/obs_mxubvkk6_16574d8e1917
tags: ["AgentMemory API", "HTTP endpoint reachability", "localhost vs LAN connectivity", "commandrun"]
timestamp: 2026-12-19T11:22:41.238986+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A diagnostic curl check compared AgentMemory API reachability from localhost versus the LAN address. The LAN search endpoint responded successfully, while the local sessions endpoint timed out with no HTTP response, suggesting a local listener or routing issue.

## Facts
- Local check to http://127.0.0.1:3111/agentmemory/sessions returned HTTP status 000 after a 20.001888s timeout, indicating the local endpoint did not respond within the limit.
- LAN check to http://10.1.2.1:3111/agentmemory/search with a one-item query returned HTTP 200 in about 2.478128s.
- The terminal command overall took 23.356 seconds and exited with code 0.

## Concepts
- AgentMemory API
- HTTP endpoint reachability
- localhost vs LAN connectivity

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
