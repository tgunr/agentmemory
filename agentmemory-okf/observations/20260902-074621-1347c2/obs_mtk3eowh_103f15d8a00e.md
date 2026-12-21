---
type: FileRead
title: Read resolveStoredSession session resolution logic
description: Lines 1423-1518 of use-session-actions/utils.ts
resource: agentmemory://observation/obs_mtk3eowh_103f15d8a00e
tags: ["session resolution", "multi-profile routing", "session caching", "fail-closed security", "デスクトップ セッション管理", "fileread"]
timestamp: 2026-09-02T12:49:05.675721+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 7
confidence: 1
---
# Summary

Read the resolveStoredSession function which handles session resume routing across multiple profiles. The function implements fail-closed security when an owner route is specified, preventing stale routes from opening sessions on the wrong connection. For unowned sessions it probes the active profile first, then other profiles individually, caching each resolved result. This is core session routing logic in the desktop app.

## Facts
- Function resolveStoredSession(storedSessionId, ownerRoute?) resolves a stored session ID to SessionInfo | undefined
- When ownerRoute is provided, cache match is validated against connectionId and profile; on fetch failure it returns undefined (fail-closed) to prevent cross-connection opens
- Without ownerRoute, a cached row with no profile is treated as unresolved when multiple profiles exist (#67603 family cross-profile open asymmetry)
- Lookup order: active profile via getSession, then probes each remaining profile by id; each hit is upserted to the resolved session cache
- Older backends that omit profile field get the probed/active profile back-filled; a present backend stamp is preserved

## Concepts
- session resolution
- multi-profile routing
- session caching
- fail-closed security
- デスクトップ セッション管理

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 7 · Confidence: 1_
