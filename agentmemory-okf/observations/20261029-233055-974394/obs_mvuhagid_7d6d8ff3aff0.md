---
type: Search
title: SessionActionsMenu/SessionContextMenu references found in test files
description: grep search in desktop app src excluding session-actions-menu.tsx
resource: agentmemory://observation/obs_mvuhagid_7d6d8ff3aff0
tags: ["React component testing", "session actions menu", "context menu", "test mocking", "search"]
timestamp: 2026-10-30T04:34:49.233379+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

A grep search located all references to SessionActionsMenu and SessionContextMenu across TypeScript test files. The matches appear in session-row.test.tsx where both components are mocked, and in session-actions-menu.test.tsx where they are imported and exercised end-to-end without DropdownMenu mocking. This establishes the test coverage boundary for these session menu components.

## Facts
- Command searched .tsx files under /Users/davec/.hermes/hermes-agent/apps/desktop/src for SessionContextMenu or SessionActionsMenu
- session-row.test.tsx lines 127-139 contains mock implementations of SessionActionsMenu and SessionContextMenu
- session-actions-menu.test.tsx imports both components from './session-actions-menu'
- session-actions-menu.test.tsx line 11 states tests exercise real SessionActionsMenu end-to-end without DropdownMenu mock
- Test usages include props: sessionId, title, profile, onDelete, onArchive, archived

## Concepts
- React component testing
- session actions menu
- context menu
- test mocking

## Files
- `./app/chat/sidebar/session-row.test.tsx`
- `./app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
