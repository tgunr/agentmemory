---
type: file_edit
title: Moved "Move to profile" test case inside describe block in session-actions-menu.test.tsx
description: Indentation/structure fix in sidebar session actions menu tests
resource: agentmemory://observation/obs_mxix448c_8fb425ae299b
tags: ["React Testing Library", "session actions menu", "profile move", "test restructuring", "file_edit"]
timestamp: 2026-12-11T11:43:57.804107+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

The patch restructured the test file so the "Move to profile" submenu test sits inside the existing describe block rather than after it, with proper indentation. This test covers the profile-side twin of the project move feature: it mocks moveSessionToProfile, opens the session actions menu, navigates to the "Move to profile" submenu, verifies only non-owner profiles appear, clicks a target profile, and asserts both moveSessionToProfile and closeSessionTile are invoked with the expected arguments.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
- Test 'moves the session to another profile from the "Move to profile" submenu' was moved from top-level into the describe block
- Test verifies moveSessionToProfile is called with ('s1', 'work', undefined) and closeSessionTile is called with 's1'
- Test asserts the submenu excludes the session's current profile ('default') and includes 'Work Horse'
- Patch succeeded with no errors

## Concepts
- React Testing Library
- session actions menu
- profile move
- test restructuring

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 4 · Confidence: 1_
