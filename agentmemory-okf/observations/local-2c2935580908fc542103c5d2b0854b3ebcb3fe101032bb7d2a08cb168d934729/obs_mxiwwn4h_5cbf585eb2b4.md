---
type: file_edit
title: Add "Move to Profile" submenu in session actions menu
description: session-actions-menu.tsx
resource: agentmemory://observation/obs_mxiwwn4h_5cbf585eb2b4
tags: ["React component", "context menu submenu", "session actions", "file_edit"]
timestamp: 2026-12-11T11:38:09.041306+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A new "Move to Profile" submenu was added to the session actions menu, rendering MoveToProfileItems inside a kit.Sub with an account icon trigger disabled when no session exists. This provides profile-switching functionality from the session context menu.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- Inserted a kit.Sub block after the existing Sub menu, before tabItems conditional
- New submenu trigger labeled t.sidebar.projects.moveToProfile with account icon, disabled when !sessionId
- SubContent renders MoveToProfileItems component with kit, profile, sessionId props
- Patch applied successfully with no errors

## Concepts
- React component
- context menu submenu
- session actions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 5 · Confidence: 1_
