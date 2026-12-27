---
type: CommandRun
title: Git show of commit 8a4c1b8d84: "Move session to another profile from row menu"
description: Feature commit adding 'Move to profile' submenu to session actions menu
resource: agentmemory://observation/obs_mxiwxex2_38301c3e82c9
tags: ["session move to profile", "session actions menu", "gateway RPC sessions.move_to_profile", "profile store", "commandrun"]
timestamp: 2026-12-11T11:38:45.062061+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

Inspected commit 8a4c1b8d84 which introduces a feature to move a session to another profile from the row menu. The diff shows test changes for session-actions-menu.test.tsx wiring up profile store mocks and new i18n keys; the commit also touches gateway RPC (sessions.move_to_profile) and a projects store helper. Output was truncated before showing the full new test block.

## Facts
- Commit 8a4c1b8d84 by davec on 2026-10-30, cherry-picked from e71d1e93f95e2e9be76dd873c912f95e30c6a74e
- Adds 'Move to profile' submenu to session actions menu, backed by gateway sessions.move_to_profile RPC (session_controls + methods_session) and a projects store helper moveSessionToProfile
- Test file session-actions-menu.test.tsx updated: imports moveSessionToProfile and closeSessionTile; mocks profile store ($profiles, normalizeProfileKey, profileLabel, refreshProfiles) and session-states closeSessionTile
- New i18n keys added: moveNoProfiles, movedToProfile, moveToProfile
- Submenu lists every other profile except the session's current owner; selecting one moves the whole session to that profile

## Concepts
- session move to profile
- session actions menu
- gateway RPC sessions.move_to_profile
- profile store

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 6 · Confidence: 1_
