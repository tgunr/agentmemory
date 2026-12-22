---
type: Search
title: sessionTiles store references across desktop app
description: grep in ~/.hermes/hermes-agent/apps/desktop/src for $sessionTiles store and persistence usage
resource: agentmemory://observation/obs_mtye31cx_3050c52666ec
tags: ["sessionTiles store", "store/session-states", "useStore and useStoresSelector", "session tile lifecycle", "storedSessionId and runtimeId mapping", "search"]
timestamp: 2026-09-12T12:56:44.187450+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

A search of the desktop app source located all references to the session tiles store and confirmed its origin in @/store/session-states. Tile objects carry storedSessionId, runtimeId, and workspaceTabTitle fields, with tests seeding and clearing the store. This mapping is useful for tracing session tile lifecycle and locating any persistence behavior.

## Facts
- $sessionTiles is imported from @/store/session-states in app/chat/sidebar/session-actions-menu.tsx, app/chat/composer/index.tsx, app/chat/session-tile.tsx, app/model-picker-overlay.tsx, and test files.
- Read access uses useStore or useStoresSelector with $sessionTiles in session-actions-menu.tsx:212, composer/index.tsx:955, session-tile.tsx:191 and :336, and model-picker-overlay.tsx:45.
- Direct reads use $sessionTiles.get() to find tiles by storedSessionId or workspaceTabTitle in session-tile.tsx at lines 438, 543, 553, 561, 581, and 773.
- Tests write tiles via $sessionTiles.set([]) or $sessionTiles.set([{ storedSessionId, runtimeId }]) and [{ ownerRoute, storedSessionId }] in session-tile-actions.test.ts and session-tile.test.ts.
- No persist or localStorage matches were returned by this grep despite the pattern including those terms.

## Concepts
- sessionTiles store
- store/session-states
- useStore and useStoresSelector
- session tile lifecycle
- storedSessionId and runtimeId mapping

## Files
- `app/chat/sidebar/session-actions-menu.tsx`
- `app/chat/composer/index.tsx`
- `app/chat/session-tile.tsx`
- `app/model-picker-overlay.tsx`
- `app/chat/session-tile-actions.test.ts`
- `app/chat/session-tile.test.ts`

_Importance: 2 · Confidence: 1_
