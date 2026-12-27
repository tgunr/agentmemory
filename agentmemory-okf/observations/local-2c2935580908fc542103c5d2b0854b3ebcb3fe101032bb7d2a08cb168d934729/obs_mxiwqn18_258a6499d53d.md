---
type: CommandRun
title: Git show commit: move session to another profile menu
description: Inspected commit 8a4c1b8d84 diff for session-actions-menu.tsx
resource: agentmemory://observation/obs_mxiwqn18_258a6499d53d
tags: ["session management", "profile move", "desktop sidebar", "React component", "gateway RPC", "cherry-pick", "commandrun"]
timestamp: 2026-12-11T11:33:28.988569+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The inspected commit adds a "Move to profile" submenu to the session row actions menu. It wires the UI to profile and session stores, excludes the current owner profile, refreshes available profiles on open, performs the move, closes the stale source-profile tile, and notifies success.

## Facts
- Commit 8a4c1b8d84615b729bed92f156dee42606def9a1 authored by davec on Fri Oct 30 01:28:59 2026 -0500.
- Commit message: feat(desktop,gateway): move a session to another profile from the row menu.
- Commit was cherry-picked from e71d1e93f95e2e9be76dd873c912f95e30c6a74e.
- Changed file: apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx.
- Added profile store imports: $profiles, normalizeProfileKey, profileLabel, and refreshProfiles.
- Added projects/session store helpers: moveSessionToProfile and closeSessionTile.
- New MoveToProfileItems component lists profiles excluding the session's current owner profile.
- MoveToProfileItems calls refreshProfiles when the submenu opens.
- Selecting a target calls moveSessionToProfile(sessionId, normalized target profile, current owner profile), then closes the session tile and shows a success notification.
- Commit message states it includes UI and backend tests.

## Concepts
- session management
- profile move
- desktop sidebar
- React component
- gateway RPC
- cherry-pick

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`

_Importance: 6 · Confidence: 1_
