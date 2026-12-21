---
type: CommandRun
title: Navigated to agentmemory dashboard at localhost:3113
description: browser_navigate to http://localhost:3113/ redirected to #dashboard
resource: agentmemory://observation/obs_mrtmfdga_eb90071c37af
tags: ["agentmemory dashboard", "memory compression engine", "system health monitoring", "circuit breaker pattern", "commandrun"]
timestamp: 2026-07-20T19:32:01.110740+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Navigated to the agentmemory viewer dashboard running on localhost:3113. The dashboard displays system health metrics, session counts, graph statistics, function metrics, and recent activity. Notable observation includes a memory heap tight note at 80% RSS with 98MB usage, and the mem::compress function has been called 2148 times with 91% success rate.

## Facts
- URL: http://localhost:3113/#dashboard
- Page title: agentmemory viewer
- 113 sessions (3 active), 3 memories, 0 lessons, 0 crystals
- Graph: 569 nodes, 587 edges; Health: healthy, connected
- 2208 function calls, 2 functions tracked
- Circuit breaker: CLOSED, 0 failures
- Token savings: 0% (~0 tokens · 0ct saved)
- Heap: 44/55 MB, RSS: 98 MB, External: 6 MB, CPU: 1.6%, Event loop: 0.1 ms
- Uptime: 28m
- Note: memory_heap_tight_80%_rss98mb
- Function metrics: mem::compress called 2148 times, 91% success, 197 fails, avg latency 19622 ms, quality 92.86
- Recent sessions table shows project "davec" with ACTIVE and COMPLETED statuses

## Concepts
- agentmemory dashboard
- memory compression engine
- system health monitoring
- circuit breaker pattern

## Files
- `http://localhost:3113/#dashboard`

_Importance: 5 · Confidence: 1_
