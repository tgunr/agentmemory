---
type: file_edit
title: Update session actions menu tests for profile moves
description: Patched session-actions-menu.test.tsx mocks and localization strings
resource: agentmemory://observation/obs_mvuhc04i_b30cee54e60d
tags: ["Vitest mocking", "profile store", "session actions menu", "test fixture updates", "TypeScript", "file_edit"]
timestamp: 2026-10-30T04:36:01.311168+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

An execute_code script used hermes_tools.patch to update a Vitest test file for the sidebar session actions menu. The changes add profile-related test strings, mocks, and store functions so tests can cover moving sessions to profiles. This prepares the test suite for profile-aware session move behavior.

## Facts
- Applied three patch operations to /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx using hermes_tools.patch; all returned success diffs.
- Added localization keys moveNoProfiles, movedToProfile, and moveToProfile to the session actions menu test strings while retaining existing project-related keys.
- Added vi.mock('@/store/profile', ...) exporting $profiles with default and Work Horse/work entries, plus normalizeProfileKey, profileLabel, and refreshProfiles.
- Added moveSessionToProfile: vi.fn() to the mocked @/store/projects module alongside moveSessionToProject.
- Added closeSessionTile: vi.fn() to the mocked session store alongside closeAllOpenSessionTiles and openSessionTile.
- Execution reported exit_code 0 and tool_calls_made 3.

## Concepts
- Vitest mocking
- profile store
- session actions menu
- test fixture updates
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 5 · Confidence: 1_
