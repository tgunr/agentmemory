---
type: file_edit
title: Add closeSessionTile mock to session-actions-menu test
description: Missing mock added to @/store/windows mock in test file
resource: agentmemory://observation/obs_mxiwzuyt_cf087dac3b1c
tags: ["vitest mock", "session tile store", "file_edit"]
timestamp: 2026-12-11T11:40:39.173789+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A missing `closeSessionTile` mock was added to the `@/store/windows` mock in the session-actions-menu test file, matching the existing pattern of `vi.fn()` mocks for session tile actions. This keeps the test mock complete with the store's exported API.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
- Added `closeSessionTile: vi.fn(),` to the store mock, between closeAllOpenSessionTiles and openSessionTile
- Patch succeeded with no errors

## Concepts
- vitest mock
- session tile store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
