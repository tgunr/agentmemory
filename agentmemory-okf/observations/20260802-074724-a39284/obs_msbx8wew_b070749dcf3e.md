---
type: file_edit
title: Add tests for forgetting 404'd remembered session IDs
description: Vitest coverage for resolveStoredSession stale-id handling
resource: agentmemory://observation/obs_msbx8wew_b070749dcf3e
tags: ["Vitest unit testing", "vi.mocked module mocking", "session resolution", "remembered session id persistence", "404 vs transient error handling", "cross-profile gateway routing", "cold start session restore", "file_edit"]
timestamp: 2026-08-02T14:54:46.027901+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 5
confidence: 1
---
# Summary

Extended resolve-stored-session.test.ts with two tests defining the stale remembered-session semantics: only a genuine 404 across all profiles clears the persisted last-session id (setRememberedSessionId(null, activeProfile)), while transient errors such as 500 leave it intact. This locks in the behavior that dead session ids are pruned on cold start without discarding ids recoverable from temporary backend failures.

## Facts
- Added test: 'forgets a remembered last-session id that 404s on every profile' — sets profiles to ('default','meta'), active gateway profile to 'meta', remembers id 'gone', mocks getSession to always reject with '404: Session not found'; asserts resolveStoredSession('gone') resolves undefined and setRememberedSessionId was called with (null, 'meta').
- Added test: 'does NOT forget the remembered id on a transient (non-404) error' — remembered id 'flaky', getSession rejects with '500: Internal Server Error'; asserts resolved is undefined and setRememberedSessionId was NOT called.
- Tests dynamically import getRememberedSessionId and setRememberedSessionId from '@/store/session' and wrap them with vi.mocked.
- Uses module-level mocks: mockGetSession, $profiles, $activeGatewayProfile, and a profiles('default','meta') helper.
- Rationale in comment: a persisted last session purged from the backend (cross-profile rotation, manual delete) 404s on all profiles and must be forgotten so cold starts don't re-404 every launch.
- Lint skipped for .ts file — LSP server handles TypeScript, shell linter skipped.

## Concepts
- Vitest unit testing
- vi.mocked module mocking
- session resolution
- remembered session id persistence
- 404 vs transient error handling
- cross-profile gateway routing
- cold start session restore

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 5 · Confidence: 1_
