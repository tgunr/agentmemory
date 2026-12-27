---
type: file_edit
title: Reorder imports in session-actions-menu.tsx
description: Move $profiles to front of profile store import
resource: agentmemory://observation/obs_mvuhblp1_87dce909d05d
tags: ["import ordering", "React/TypeScript frontend", "file_edit"]
timestamp: 2026-10-30T04:35:42.611145+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 1
confidence: 1
---
# Summary

Reordered the named imports from the profile store so $profiles appears first, with no functional change to the code.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- Import changed from { normalizeProfileKey, profileLabel, $profiles, refreshProfiles } to { $profiles, normalizeProfileKey, profileLabel, refreshProfiles }
- Source module: @/store/profile

## Concepts
- import ordering
- React/TypeScript frontend

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 1 · Confidence: 1_
