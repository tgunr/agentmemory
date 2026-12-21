---
type: file_edit
title: Add remembered-session mock resets to test beforeEach
description: Patching resolve-stored-session.test.ts to reset mockGetRememberedSessionId and mockSetRememberedSessionId in beforeEach
resource: agentmemory://observation/obs_msbx9poq_a27c089e498e
tags: ["test isolation", "mock reset", "beforeEach hook", "stored session resolution", "session hooks", "file_edit"]
timestamp: 2026-08-02T14:55:23.972654+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 4
confidence: 1
---
# Summary

A patch added mock reset calls for the remembered-session getter and setter to the beforeEach block of the resolve-stored-session test, completing the cleanup that already covered sessions, profiles, active gateway profile, and getSession. This prevents cross-test leakage from remembered-session state.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts
- Added two lines to the existing beforeEach hook: mockGetRememberedSessionId.mockReset() and mockSetRememberedSessionId.mockReset()
- Existing beforeEach already reset $sessions, $profiles (default/meta), $activeGatewayProfile, and mockGetSession
- The new resets ensure remembered-session mocks are cleared between test cases for test isolation

## Concepts
- test isolation
- mock reset
- beforeEach hook
- stored session resolution
- session hooks

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`

_Importance: 4 · Confidence: 1_
