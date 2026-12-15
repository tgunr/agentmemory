---
type: Search
title: Search for 'unread' pattern in hermes-agent
description: File search across the hermes-agent repository
resource: agentmemory://observation/obs_mt5j5wf3_7db180a0d975
tags: ["state management", "unread notification logic", "session management", "search"]
timestamp: 2026-08-23T08:13:36.733105+00:00
source: agentmemory
session_id: 20260823_031146_0af93d
importance: 3
confidence: 1
---
# Summary

The agent performed a codebase-wide search for the term 'unread' to identify logic related to unread notifications or session states. This likely points to desktop application state management or status tracking within the gateway.

## Facts
- Found 50 files containing the pattern 'unread'
- Relevant files include desktop store management (session-unread.ts, session-unread-remote.ts) and tests
- Search path: /Users/davec/.hermes/hermes-agent

## Concepts
- state management
- unread notification logic
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-unread.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-unread-remote.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-unread-remote.test.ts`

_Importance: 3 · Confidence: 1_
