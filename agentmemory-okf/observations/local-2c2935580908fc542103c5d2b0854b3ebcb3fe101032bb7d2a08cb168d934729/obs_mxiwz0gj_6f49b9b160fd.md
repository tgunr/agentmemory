---
type: FileRead
title: Inspected SessionActionsMenu test mocks and assertions
description: apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
resource: agentmemory://observation/obs_mxiwz0gj_6f49b9b160fd
tags: ["React testing mocks", "Session actions menu", "Worktree move", "fileread"]
timestamp: 2026-12-11T11:39:59.635515+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A grep of the SessionActionsMenu test file revealed the relevant mocked store dependencies and assertion locations. The inspected tail confirms worktree-move behavior is tested, including toast feedback and portal session membership restoration parameters.

## Facts
- refreshProjectTree is imported from '@/store/projects' and mocked to return Promise.resolve()
- closeAllOpenSessionTiles is mocked from '@/store/session-states'
- SessionActionsMenu test suite begins at describe('SessionActionsMenu')
- Tests assert refreshProjectTree is not called in one case and called once in another
- Test tail verifies toast message 'Moved to Worktree Folder.' and calls restorePortalSessionMembershipSynced with owner, 'wt-chat', and backendSupported/fallbackProject options

## Concepts
- React testing mocks
- Session actions menu
- Worktree move

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
