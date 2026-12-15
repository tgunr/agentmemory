---
type: Search
title: Search for session state management functions
description: Searching src directory for session lifecycle handlers
resource: agentmemory://observation/obs_mrxfkf6k_f3f0fbe9da4e
tags: ["session state management", "stateful session tracking", "TypeScript testing", "search"]
timestamp: 2026-07-23T11:31:04.023740+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 4
confidence: 1
---
# Summary

The search identified several functions responsible for managing session states (attention, working, finished). These functions appear to manipulate sets of session IDs to track active and completed sessions.

## Facts
- Pattern searched: setSessionAttention|setSessionWorking|setSessionFinished
- Found 197 total matches across the project
- session.test.ts confirms these functions manage session IDs in state (e.g., $attentionSessionIds, $finishedSessionIds)

## Concepts
- session state management
- stateful session tracking
- TypeScript testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.test.ts`

_Importance: 4 · Confidence: 1_
