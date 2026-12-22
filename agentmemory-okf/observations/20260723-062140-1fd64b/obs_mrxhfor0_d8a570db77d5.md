---
type: Search
title: Found auto-crystallize registration and cleanup timer
description: Grep results from agentmemory TypeScript functions directory
resource: agentmemory://observation/obs_mrxhfor0_d8a570db77d5
tags: ["setInterval", "registerFunction", "auto-crystallize", "periodic cleanup timer", "search"]
timestamp: 2026-07-23T12:23:22.375434+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

A terminal grep search located the mem::auto-crystallize function registration in crystallize.ts and a periodic cleanup timer using setInterval in dedup.ts, revealing how auto-crystallization and scheduled cleanup are wired into the agent memory system.

## Facts
- sdk.registerFunction("mem::auto-crystallize", is defined in crystallize.ts at line 148
- dedup.ts declares a cleanupTimer using setInterval at line 13
- dedup.ts starts the cleanup timer at line 16 with CLEANUP_INTERVAL_MS

## Concepts
- setInterval
- registerFunction
- auto-crystallize
- periodic cleanup timer

## Files
- `/Volumes/AI/agentmemory/src/functions/crystallize.ts`
- `/Volumes/AI/agentmemory/src/functions/dedup.ts`

_Importance: 4 · Confidence: 1_
