---
type: FileRead
title: Read session-actions-menu test file (lines 840-874)
description: End of test file covering "Move to profile" submenu behavior
resource: agentmemory://observation/obs_mxix32u5_df23804133fa
tags: ["session actions menu", "profile move submenu", "Vitest React Testing Library", "fileread"]
timestamp: 2026-12-11T11:43:09.341759+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

Read the tail of the session-actions-menu test file, which covers the "Move to profile" submenu feature. The test confirms that moving a session to another profile triggers moveSessionToProfile and then closes the session tile, since the moved session's row leaves the current store.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx (874 lines total)
- Final test verifies "Move to profile" submenu lists every other profile except the session's current owner
- Test mocks moveSessionToProfile resolving with { donor_retired: true, profile: 'work', session_key: 's1' }
- Test asserts moveSessionToProfile called with ('s1', 'work', undefined)
- Test asserts closeSessionTile called with 's1' after move (tab removed since store no longer holds row)
- Current owner profile ('default') is excluded from submenu; 'Work Horse' profile is available target

## Concepts
- session actions menu
- profile move submenu
- Vitest React Testing Library

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
