---
type: Search
title: Search for BlueBubbles reconnection logic
description: Searching for connection/reconnection patterns in Python files
resource: agentmemory://observation/obs_mtbl49tg_8651ec6d4efb
tags: ["reconnection watcher", "supervised task spawning", "error recovery", "asyncio supervision", "search"]
timestamp: 2026-08-27T13:54:57.073930+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The search identified the location of the reconnection watcher logic within the gateway service. This confirms how the system handles platform startup failures and ensures resilience through supervised task spawning.

## Facts
- Found 13 matches across the gateway directory.
- In run.py, line 13524 starts the background reconnection watcher for failed platforms.
- The watcher is spawned via _spawn_supervised to ensure it can be detected and respawned if it dies (#70344).

## Concepts
- reconnection watcher
- supervised task spawning
- error recovery
- asyncio supervision

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
