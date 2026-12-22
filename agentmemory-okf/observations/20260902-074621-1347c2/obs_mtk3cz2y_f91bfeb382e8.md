---
type: FileRead
title: Test file read with unresolved merge conflict
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts
resource: agentmemory://observation/obs_mtk3cz2y_f91bfeb382e8
tags: ["git merge conflict", "vitest unit testing", "session store management", "profile ownership", "fileread"]
timestamp: 2026-09-02T12:47:45.557669+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

A unit test file for resolveStoredSession was read and contains an unresolved git merge conflict in the import statements. The conflicting branches differ on session store imports, with origin/main adding project tree and cron/messaging session imports. The tests validate session resolution logic including profile ownership, cache hits, and dead-id eviction without touching Electron localStorage.

## Facts
- File contains unresolved git merge conflict markers (<<<<< HEAD, =======, >>>> origin/main) in the import block
- HEAD imports $sessions, getRememberedSessionId, setRememberedSessionId from @/store/session
- origin/main imports $projectTree from @/store/projects and $cronSessions, $messagingSessions, $sessions from @/store/session
- Tests mock @/hermes and @/store/session using vitest vi.mock with importActual passthrough
- Test suite covers resolveStoredSession profile ownership, cached row hits, profile-less sessions, single vs multi-profile users, and active profile stamping

## Concepts
- git merge conflict
- vitest unit testing
- session store management
- profile ownership

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 3 · Confidence: 1_
