---
type: discovery
title: Inspect AgentMemory Observation Schema
description: Querying local agentmemory API to understand observation structure
resource: agentmemory://observation/obs_mtg0l4bg_4e5a679051a9
tags: ["agentmemory schema", "observation structure", "memory compression", "discovery"]
timestamp: 2026-08-30T16:19:02.039174+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The agent executed a shell script to fetch and inspect existing observations from the local agentmemory service. This confirms the internal data structure used for memory compression and storage.

## Facts
- Session ID cb731076e754 contains 2 observations
- Observation schema includes: concepts, confidence, facts, files, id, importance, narrative, sessionId, subtitle, timestamp, title, type
- Data retrieved from http://127.0.0.1:3111/agentmemory/observations

## Concepts
- agentmemory schema
- observation structure
- memory compression

## Files
- `/tmp/am-sessions.json`
- `/tmp/am-obs.json`

_Importance: 5 · Confidence: 1_
