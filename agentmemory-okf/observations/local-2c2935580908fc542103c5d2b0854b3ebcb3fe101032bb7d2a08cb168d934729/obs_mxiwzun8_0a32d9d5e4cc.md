---
type: file_edit
title: Add profile store mock and moveSessionToProfile to session-actions-menu test
description: Test file update in desktop sidebar tests
resource: agentmemory://observation/obs_mxiwzun8_0a32d9d5e4cc
tags: ["vitest mocking", "profile store", "session actions menu", "file_edit"]
timestamp: 2026-12-11T11:40:38.756761+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A patch was applied to the session-actions-menu test file to mock the profile store module and add the moveSessionToProfile mock. This supports testing profile-related session actions (e.g., moving sessions between profiles) by providing controlled mock data for profiles and the move function.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
- Added vi.mock for @/store/profile with $profiles atom (two profiles: default and "Work Horse"/work), normalizeProfileKey, profileLabel, and refreshProfiles functions
- Added moveSessionToProfile: vi.fn() to the existing @/store/projects mock

## Concepts
- vitest mocking
- profile store
- session actions menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 4 · Confidence: 1_
