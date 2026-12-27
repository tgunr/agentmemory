---
type: discovery
title: Main branch retains "Move to profile" submenu; working tree lacks it
description: Comparing session-actions-menu.tsx between main and current side
resource: agentmemory://observation/obs_mxiy3mcq_b3c26b76444c
tags: ["merge conflict resolution", "session actions menu", "move to profile", "feature regression", "discovery"]
timestamp: 2026-12-11T12:11:34.250935+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 7
confidence: 1
---
# Summary

Command compared main branch against the current working tree for session-actions-menu.tsx. Main still contains the full "Move to profile" submenu implementation (import, handler, and UI label), while the current side only retains the "Move to project" portal sync paths. This indicates the profile-move feature may have been lost and needs to be restored.

## Facts
- File: apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx
- On main: imports moveSessionToProfile (line 60) alongside moveSessionToProject (61) and moveSessionToPortalProjectSynced (52)
- On main: "Move to profile" submenu defined around lines 312-343 with moveSessionToProfile(sessionId, normalizeProfileKey(node.name), profile || session?.profile)
- On main: UI label t.sidebar.projects.moveToProfile at line 934
- Current working tree only contains moveSessionToPortalProjectSynced calls (lines 73, 114); no moveSessionToProfile references remain
- The "Move to profile" feature appears dropped in the current side during merge resolution

## Concepts
- merge conflict resolution
- session actions menu
- move to profile
- feature regression

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 7 · Confidence: 1_
