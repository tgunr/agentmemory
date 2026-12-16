---
type: Search
title: Search for session state management functions
description: Searching for session lifecycle method calls in src directory
resource: agentmemory://observation/obs_mrxfklyj_ac3dd7310d3d
tags: ["session state management", "state machine", "session lifecycle", "search"]
timestamp: 2026-07-23T11:31:12.808137+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 3
confidence: 0.9
---
# Summary

The search identified files containing calls to session state management functions. This helps locate where the application transitions between session states (attention, working, finished).

## Facts
- Found 4 occurrences of session state methods
- Methods searched: setSessionAttention, setSessionFinished, setSessionWorking

## Concepts
- session state management
- state machine
- session lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-watchdog.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-state-cache.ts`

_Importance: 3 · Confidence: 0.9_
