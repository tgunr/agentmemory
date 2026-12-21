---
type: Search
title: Located profile tag and SessionContextMenu references
description: Grep of desktop React TSX files under hermes-agent apps/desktop/src
resource: agentmemory://observation/obs_mvuhajf5_a2b9ffc691bf
tags: ["ProfileTag", "session.profile", "SessionContextMenu", "React TSX sidebar", "grep search", "search"]
timestamp: 2026-10-30T04:34:53.005981+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 2
confidence: 1
---
# Summary

A grep searched the desktop React TSX sources for profile handling and SessionContextMenu usage. It found ProfileTag rendering in session-row.tsx and several related sidebar/menu files referencing SessionContextMenu. This maps where session profile display and context-menu integration live.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src and searched TSX files for profile= and SessionContextMenu.
- app/chat/sidebar/session-row.tsx line 209 pushes a ProfileTag with profile={session.profile} into trailing.
- app/chat/sidebar/session-row.tsx lines 337 and 367 pass profile={session.profile}.
- SessionContextMenu references appear in app/chat/sidebar/session-row.test.tsx, app/chat/sidebar/session-actions-menu.tsx, app/chat/sidebar/session-actions-menu.test.tsx, app/chat/sidebar/session-row.tsx, and app/chat/session-tile.tsx.
- The command exited with code 0.

## Concepts
- ProfileTag
- session.profile
- SessionContextMenu
- React TSX sidebar
- grep search

## Files
- `app/chat/sidebar/session-row.tsx`
- `app/chat/sidebar/session-row.test.tsx`
- `app/chat/sidebar/session-actions-menu.tsx`
- `app/chat/sidebar/session-actions-menu.test.tsx`
- `app/chat/session-tile.tsx`

_Importance: 2 · Confidence: 1_
