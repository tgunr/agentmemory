---
type: FileRead
title: Read viewer dashboard rendering logic in index.html
description: /Volumes/AI/agentmemory/src/viewer/index.html lines 1419-1448
resource: agentmemory://observation/obs_mrtm4snl_add188a6c290
tags: ["viewer dashboard", "HTML stat cards", "circuit breaker indicator", "agentmemory demo", "fileread"]
timestamp: 2026-07-20T19:23:47.596863+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Read a slice of the agentmemory viewer index.html showing how the dashboard builds HTML stat cards and the first-run empty-state prompt that directs users to run the demo command. This reveals the viewer's metrics display and onboarding flow.

## Facts
- File read: /Volumes/AI/agentmemory/src/viewer/index.html, offset 1419, limit 90
- Code renders HTML stat cards for Sessions, Memories, Lessons, Crystals, Graph Nodes, Health, Function Calls, and Circuit Breaker
- Empty state displays "First run → magical moment in 10 seconds" and suggests running `npx @agentmemory/agentmemory demo`
- tokenBudget defaults to 2000 via URLSearchParams; estFull = totalObs * 80
- Circuit breaker indicator uses cb-closed / cb-open / cb-half-open classes

## Concepts
- viewer dashboard
- HTML stat cards
- circuit breaker indicator
- agentmemory demo

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 3 · Confidence: 1_
