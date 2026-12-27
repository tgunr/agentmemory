---
type: file_edit
title: Updated test imports for session move/close features
description: session-actions-menu.test.tsx
resource: agentmemory://observation/obs_mxiwzu45_ecf8cf562aee
tags: ["session management", "profile migration", "test imports", "file_edit"]
timestamp: 2026-12-11T11:40:38.069560+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A test file import update to support new session management functionality. The change pulls in moveSessionToProfile (for moving sessions between profiles) and closeSessionTile (for closing session tiles), likely to support new test cases for these features.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx
- Added moveSessionToProfile to imports from @/store/projects
- Added closeSessionTile to imports from @/store/session-states
- Patch applied successfully with no errors

## Concepts
- session management
- profile migration
- test imports

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 3 · Confidence: 1_
