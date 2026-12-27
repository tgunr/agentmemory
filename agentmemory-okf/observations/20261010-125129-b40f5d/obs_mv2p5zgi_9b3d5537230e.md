---
type: Search
title: Search for session-context references and store directory listing
description: Exploring session-context-drift usage across desktop app
resource: agentmemory://observation/obs_mv2p5zgi_9b3d5537230e
tags: ["session context drift", "session isolation", "search"]
timestamp: 2026-10-10T17:57:44.510940+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A grep found session-context-drift usages spread across session-actions and prompt-actions hooks, with corresponding test files. The store/ directory is populated with numerous state modules.

## Facts
- sessionContextDrift defined in ./app/session/hooks/session-context-drift.ts
- Imported in use-session-actions/index.ts (lines 166, 831, 960, 3069) and use-prompt-actions/submit.ts (line 44)
- use-prompt-actions/utils.ts references session-context-drift at line 710
- Tests exist: session-context-drift.test.ts, use-session-actions.test.tsx, use-prompt-actions/index.test.tsx
- use-session-actions.test.tsx imports pinnedOwnerCount, pinnedStoredSessionIdsForOwner, releaseStoredSessionPins from session-context-drift
- store/ directory exists with many files (358 entries)

## Concepts
- session context drift
- session isolation

## Files
- `app/session/hooks/session-context-drift.ts`
- `app/session/hooks/use-session-actions/index.ts`
- `app/session/hooks/use-prompt-actions/submit.ts`
- `app/session/hooks/use-prompt-actions/utils.ts`

_Importance: 3 · Confidence: 1_
