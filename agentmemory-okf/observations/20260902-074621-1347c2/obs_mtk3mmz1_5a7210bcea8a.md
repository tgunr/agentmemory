---
type: file_edit
title: Added tests for forgetting dead remembered session id on 404
description: Testing resolveStoredSession behavior for purged vs. transient session errors
resource: agentmemory://observation/obs_mtk3mmz1_5a7210bcea8a
tags: ["session resolution", "remembered session id", "404 handling", "transient error retry", "gateway profiles", "vitest unit tests", "file_edit"]
timestamp: 2026-09-02T12:55:16.419514+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

Added two unit tests to resolve-stored-session.test.ts covering remembered session id eviction: a dead id that 404s on all profiles must be cleared via setRememberedSessionId(null, 'meta'), while a transient 500 error must leave the remembered id intact. This guards cold-start session resolution against persistent 404 loops while preserving retry behavior for flaky backends. Lint reported unrelated TS module-resolution errors already present in the file.

## Facts
- Added test: "forgets a remembered last-session id that 404s on every profile" — sets profiles default+meta, active gateway profile 'meta', remembered id 'gone', getSession rejects with '404: Session not found'; expects resolveStoredSession to return undefined and setRememberedSessionId to be called with (null, 'meta').
- Added test: "does NOT forget the remembered id on a transient (non-404) error" — remembered id 'flaky', getSession rejects with '500: Internal Server Error'; expects undefined result and setRememberedSessionId NOT called.
- Rationale documented in comment: persisted last session may be purged from backend (cross-profile rotation, manual delete); forgetting prevents re-404 on every cold start.
- Tests inserted before existing "resolveSessionProfile routes a default-profile session from a non-default gateway" test.
- Lint output shows pre-existing TypeScript errors: unresolved module paths for '@/hermes', '@/store/profile', '@/store/projects', '@/store/session', '@/types/hermes' (TS2307), plus implicit 'any' parameters (TS7006) at lines 93 and 127.

## Concepts
- session resolution
- remembered session id
- 404 handling
- transient error retry
- gateway profiles
- vitest unit tests

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 5 · Confidence: 1_
