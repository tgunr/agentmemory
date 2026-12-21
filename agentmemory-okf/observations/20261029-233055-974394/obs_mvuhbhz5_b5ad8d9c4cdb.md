---
type: file_edit
title: Add profile and session-move imports to session-actions-menu
description: session-actions-menu.tsx
resource: agentmemory://observation/obs_mvuhbhz5_b5ad8d9c4cdb
tags: ["Zustand store imports", "session profile management", "file_edit"]
timestamp: 2026-10-30T04:35:37.473688+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Import statements were added to session-actions-menu.tsx to bring in profile-related store exports ($profiles, normalizeProfileKey, profileLabel, refreshProfiles) and moveSessionToProfile from the projects store, likely to support profile-based session management in the sidebar menu.

## Facts
- Added import: normalizeProfileKey, profileLabel, $profiles, refreshProfiles from '@/store/profile'
- Added moveSessionToProfile to the import block from '@/store/projects'
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- Patch applied successfully; lint skipped for .tsx files

## Concepts
- Zustand store imports
- session profile management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
