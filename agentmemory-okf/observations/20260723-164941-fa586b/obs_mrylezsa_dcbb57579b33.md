---
type: FileRead
title: Read session store implementation
description: Exploring session state management in session.ts
resource: agentmemory://observation/obs_mrylezsa_dcbb57579b33
tags: ["state management", "atom", "session lifecycle", "UI feedback patterns", "fileread"]
timestamp: 2026-07-24T07:02:34.650010+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 4
confidence: 1
---
# Summary

The file contains the logic for managing session states within the application store. Specifically, it implements a mechanism to show visual "pulses" for finished sessions via the $finishedSessionIds atom, ensuring the UI reflects completed background tasks until acknowledged by the user.

## Facts
- $finishedSessionIds atom tracks session IDs that have transitioned from working to idle to trigger UI pulses.
- The pulse indicator is distinct from $attentionSessionIds to separate "task complete" from "user input required" states.
- clearFinishedSessionsForProfile removes session IDs from the finished list when a user switches to a specific profile.
- setSessionFinished and setSessionWorking manage the lifecycle of session status indicators.

## Concepts
- state management
- atom
- session lifecycle
- UI feedback patterns

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 4 · Confidence: 1_
