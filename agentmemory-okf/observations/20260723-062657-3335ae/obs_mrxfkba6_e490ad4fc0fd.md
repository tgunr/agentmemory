---
type: Search
title: Search for setSessionWorking usage
description: Finding references to session working state management
resource: agentmemory://observation/obs_mrxfkba6_e490ad4fc0fd
tags: ["session state management", "state transitions", "idempotency", "search"]
timestamp: 2026-07-23T11:30:58.968380+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 5
confidence: 1
---
# Summary

The search identified the implementation and testing of the session working state. It appears to manage which sessions are currently active versus idle or recently finished.

## Facts
- Found 101 matches for pattern "setSessionWorking"
- Implementation in session.ts uses toggleMembership to update $workingSessionIds
- Tests in session.test.ts verify transitions from working to idle and ensure idempotency
- The function signature is setSessionWorking(sessionId: string | null | undefined, working: boolean)

## Concepts
- session state management
- state transitions
- idempotency

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 5 · Confidence: 1_
