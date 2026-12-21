---
type: CommandRun
title: Inspected session-row-actions.test.tsx mocks
description: Ran sed and grep on lines 60-130 of session-row-actions.test.tsx in Hermes desktop sidebar
resource: agentmemory://observation/obs_mvuhbv3t_4373824ffbd6
tags: ["Vitest vi.mock", "SessionStatesStore", "React component testing", "commandrun"]
timestamp: 2026-10-30T04:35:54.806512+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Inspected the test file for session row actions to understand how SessionStatesStore and related stores are mocked. The test uses Vitest vi.mock with importOriginal to partially mock session-states and windows stores while keeping real implementations elsewhere, enabling testing of the real SidebarSessionRow and SessionActionsMenu interaction.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-row-actions.test.tsx
- The test mocks @/store/session-states with openSessionTile: vi.fn() via async importOriginal spread
- The test mocks @/store/windows with canOpenSessionWindow: () => false and openSessionInNewWindow: vi.fn()
- Other mocked modules include @/hermes (renameSession, setSessionUnreadRemote), @/store/session, @/store/projects, @/store/notifications
- Test exercises the real SidebarSessionRow inside the real SessionActionsMenu (no menu stub)
- Command exit code: 0

## Concepts
- Vitest vi.mock
- SessionStatesStore
- React component testing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-row-actions.test.tsx`

_Importance: 5 · Confidence: 1_
