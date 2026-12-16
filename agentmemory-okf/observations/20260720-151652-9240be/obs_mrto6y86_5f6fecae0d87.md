---
type: FileRead
title: Examine consolidation function implementation
description: Reading src/functions/consolidate.ts
resource: agentmemory://observation/obs_mrto6y86_5f6fecae0d87
tags: ["memory consolidation", "observation aggregation", "concept grouping", "KV storage", "LLM prompting", "fileread"]
timestamp: 2026-07-20T20:21:27.362328+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 6
confidence: 1
---
# Summary

The user is inspecting the logic for the memory consolidation process. This function identifies clusters of related observations via concept grouping and uses an LLM to merge them into higher-level memories.

## Facts
- The function `mem::consolidate` aggregates observations from multiple sessions via KV storage.
- It filters observations by importance (>= 5) and groups them by concept.
- Consolidation is performed using `provider.compress` with a system prompt `CONSOLIDATION_SYSTEM`.
- Limits include a maximum of 10 LLM calls and a 30-second timeout per call.
- The process requires a minimum number of observations (`minObservations`, default 10) to proceed.

## Concepts
- memory consolidation
- observation aggregation
- concept grouping
- KV storage
- LLM prompting

## Files
- `/Volumes/AI/agentmemory/src/functions/consolidate.ts`

_Importance: 6 · Confidence: 1_
