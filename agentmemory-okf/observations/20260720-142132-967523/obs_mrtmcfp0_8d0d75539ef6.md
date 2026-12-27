---
type: FileRead
title: Read viewer index.html session detail renderer
description: Lines 2956-2985 of /Volumes/AI/agentmemory/src/viewer/index.html
resource: agentmemory://observation/obs_mrtmcfp0_8d0d75539ef6
tags: ["session detail view", "observation aggregation", "viewer frontend", "fileread"]
timestamp: 2026-07-20T19:29:44.048660+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Read a section of the viewer's index.html showing the renderSessionDetail function. It loads session observations, aggregates counts by type and tool, collects touched files, extracts the first user prompt, and computes session duration for display in the detail panel.

## Facts
- File: /Volumes/AI/agentmemory/src/viewer/index.html, 4210 total lines, 201485 bytes
- Function renderSessionDetail() fetches observations via apiGet('observations?sessionId=...')
- Aggregates typeCounts, toolCounts, fileSet, and firstPromptFromObs from observations
- Calculates session duration from startedAt/endedAt timestamps
- Observations include fields: type, hookType, title, toolName, files, userPrompt, narrative, startedAt, endedAt

## Concepts
- session detail view
- observation aggregation
- viewer frontend

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`

_Importance: 2 · Confidence: 1_
