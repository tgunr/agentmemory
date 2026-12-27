---
type: CommandRun
title: AgentMemory health metrics comparison over 120 seconds
description: Shell script polled localhost:3111/agentmemory/health with Bearer auth before and after a 120s sleep
resource: agentmemory://observation/obs_mxugmm82_b903506c784b
tags: ["AgentMemory health monitoring", "function metrics success/failure counts", "Bearer token authentication", "commandrun"]
timestamp: 2026-12-19T13:35:41.570016+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A long-running terminal command checked the AgentMemory service health at t0 and t120, extracting an auth secret from a local .env file and querying function metrics. Both mem::compress and mem::summarize show failure counts far exceeding success counts, with high average latencies at the second sample, indicating the service is reachable but unhealthy for these functions.

## Facts
- Command duration: 165471 ms; exit code 0; no error
- livez endpoint returned HTTP 200
- SECRET read from /home/davec/.agentmemory/.env via AGENTMEMORY_SECRET=
- At t0: mem::compress successCount=44357 failureCount=68787; mem::summarize successCount=10048 failureCount=45192
- At t120: mem::compress successCount=44357 failureCount=68798 avgLatencyMs=16806; mem::summarize successCount=10048 failureCount=45192 avgLatencyMs=4472
- Command was flagged for script execution via -c and auto-approved by a saved 'always' approval

## Concepts
- AgentMemory health monitoring
- function metrics success/failure counts
- Bearer token authentication

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
