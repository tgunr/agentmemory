---
type: file_edit
title: Added Move to Profile submenu to session actions menu
description: Modified session-actions-menu.tsx in the desktop app chat sidebar
resource: agentmemory://observation/obs_mvuhbe3d_188491e559ce
tags: ["React components", "sidebar menu", "TypeScript", "UI component library", "file_edit"]
timestamp: 2026-10-30T04:35:32.755164+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

A patch added a "Move to Profile" submenu item to the session actions menu in the chat sidebar, placing it immediately after the existing "Move to Project" item. This introduces profile-switching capability within the same UI pattern as project switching, gated by sessionId availability.

## Facts
- Inserted a new kit.Sub block containing MoveToProfileItems after the existing MoveToProjectItems block
- The new SubTrigger is disabled when sessionId is falsy and uses a Codicon account icon
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- Patch applied successfully; linting skipped for .tsx files

## Concepts
- React components
- sidebar menu
- TypeScript
- UI component library

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
