---
type: FileRead
title: Read use-statusbar-items.test.tsx (lines 1-80)
description: Vitest test for statusbar workspace menu reveal behavior
resource: agentmemory://observation/obs_muo7rgnz_01f4878e0c48
tags: ["React hook testing", "Vitest", "nanostores store mocking", "statusbar workspace menu", "fileread"]
timestamp: 2026-09-30T14:41:47.035619+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the first 80 lines of a Vitest test file for the use-statusbar-items React hook. The test verifies that the "reveal-workspace-finder" menu item appears for local connections and is hidden for remote connections, using mocked nanostores session state and a MemoryRouter wrapper. File was truncated at line 80 of 229.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx
- File is 229 lines, 8193 bytes; output showed lines 1-80 and was truncated
- Test file imports from @testing-library/react, nanostores, react, react-router, vitest
- Tests useStatusbarItems hook with MemoryRouter wrapper and mocked session stores
- $focusedTreePaneId from @/store/session-focus is mocked as a writable nanostores atom
- afterEach resets $connection, $currentCwd, $sessionTiles, $focusedTreePaneId, $selectedStoredSessionId, $sessions, $sessionStartedAt, $tileSessionFocusStartedAt
- Test "offers reveal for a local workspace and hides it when the connection is remote" checks reveal-workspace-finder menu item presence based on connection mode
- workspaceMenuIds helper renders hook and returns menu item IDs for the workspace-cwd left statusbar item

## Concepts
- React hook testing
- Vitest
- nanostores store mocking
- statusbar workspace menu

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`

_Importance: 3 · Confidence: 1_
