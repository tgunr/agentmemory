---
type: FileRead
title: Read session-actions-menu test file (first 130 lines)
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
resource: agentmemory://observation/obs_mvuhbs0x_8925681bd9fe
tags: ["React component testing", "Vitest mocking", "DropdownMenu asChild", "fileread"]
timestamp: 2026-10-30T04:35:50.812920+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Read the first 130 lines of the session-actions-menu test file. It sets up extensive mocks for stores, i18n, and hermes APIs, exercising the real SessionActionsMenu component end-to-end to catch broken asChild trigger composition.

## Facts
- File tests SessionActionsMenu and SessionContextMenu components end-to-end without DropdownMenu mock
- Mocks include @/hermes (renameSession, setApiRequestProfile, setSessionUnreadRemote), @/i18n with full sidebar translations, @/store/projects, @/store/session, @/store/session-color, @/store/session-states
- Tests verify kebab trigger opens menu via real asChild composition
- Output truncated at line 130

## Concepts
- React component testing
- Vitest mocking
- DropdownMenu asChild

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
