---
type: FileRead
title: Read resolve-stored-session.test.ts
description: Examining unit tests for session resolution logic
resource: agentmemory://observation/obs_mtk3k9zv_5959fe40e412
tags: ["vitest mocking", "session resolution", "multi-profile architecture", "state management stores", "fileread"]
timestamp: 2026-09-02T12:53:26.295247+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

The user is inspecting the unit tests for the session resolution utility. This reveals the complex logic required to handle session ownership across different gateway profiles and various session types (cron, messaging, regular).

## Facts
- The test file uses Vitest for unit testing.
- It tests `resolveStoredSession` which interacts with various stores: `$cronSessions`, `$messagingSessions`, `$sessions`, `$projectTree`, and `$profiles`.
- Mocking is used for `@/hermes` specifically for the `getSession` function.
- The logic involves multi-profile handling where a session might need to be probed against an active gateway profile or a fallback profile.
- Tests cover cache hits, profile-less sessions, and scoping lookups to specific profiles.

## Concepts
- vitest mocking
- session resolution
- multi-profile architecture
- state management stores

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 3 · Confidence: 1_
