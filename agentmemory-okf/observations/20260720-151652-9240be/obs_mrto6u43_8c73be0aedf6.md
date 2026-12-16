---
type: CommandRun
title: Inspect agent memory sessions and trigger consolidation
description: Verifying summary field population and running semantic consolidation
resource: agentmemory://observation/obs_mrto6u43_8c73be0aedf6
tags: ["agent memory", "semantic consolidation", "data schema", "upstream timeout", "commandrun"]
timestamp: 2026-07-20T20:21:22.030359+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

The agent checked the current state of agent memory sessions to see if summaries were being populated. It then attempted to trigger the semantic consolidation pipeline to refresh insights, but the request timed out.

## Facts
- Total sessions found: 114
- Sessions with embedded summaries: 69
- Summary schema includes: concepts, createdAt, filesModified, keyDecisions, narrative, observationCount, project, sessionId, title
- The consolidation pipeline request returned an 'upstream timeout' error

## Concepts
- agent memory
- semantic consolidation
- data schema
- upstream timeout

## Files
- `http://localhost:3113/agentmemory/sessions`

_Importance: 5 · Confidence: 1_
