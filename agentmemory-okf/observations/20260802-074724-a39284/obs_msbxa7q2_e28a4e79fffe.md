---
type: file_edit
title: Refactor resolveStoredSession tests to use hoisted mocks
description: Update two session-resolution tests in the use-session-actions test file
resource: agentmemory://observation/obs_msbxa7q2_e28a4e79fffe
tags: ["Vitest mocking", "dynamic import refactor", "session resolution", "remembered session id", "404 versus transient error handling", "file_edit"]
timestamp: 2026-08-02T14:55:47.348864+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 4
confidence: 1
---
# Summary

The patch simplified two tests by replacing dynamic imports and vi.mocked wrappers with already available mock functions. This preserves the expected distinction between a genuinely dead remembered session id and a transient server error.

## Facts
- Edited /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts to remove per-test dynamic imports of getRememberedSessionId and setRememberedSessionId.
- Both tests now call mockGetRememberedSessionId and mockSetRememberedSessionId directly instead of using a local vi.mocked wrapper.
- The 404 test still expects resolveStoredSession('gone') to resolve undefined and setRememberedSessionId to be called with null and 'meta'.
- The transient 500 test still expects resolveStoredSession('flaky') to resolve undefined and setRememberedSessionId not to be called.

## Concepts
- Vitest mocking
- dynamic import refactor
- session resolution
- remembered session id
- 404 versus transient error handling

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 4 · Confidence: 1_
