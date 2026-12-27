---
type: Search
title: Exported functions in session-states.ts and setSessions usage
description: Explored desktop store modules to map session state API surface
resource: agentmemory://observation/obs_mvuh82c8_a0a9f1d8b669
tags: ["session state management", "nanostores atom", "tile lifecycle", "search"]
timestamp: 2026-10-30T04:32:57.556658+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

Explored the desktop store layer to inventory session-state management APIs and their call sites. session-states.ts is a large module spanning runtime ownership, live-turn verdicts, tile lifecycle, and reconnect reconciliation; session.ts centralizes setSessions atom updates.

## Facts
- store/session-states.ts exports ~40+ session-state functions including recordSessionEventScope, runtimeSessionOwner, publishSessionState, dropSessionState, clearAllSessionStates, reconcileBusyStatesOnReconnect, openSessionTile, focusOpenSession
- store/session.ts defines setSessions at line 1491 as updateAtom wrapper; called at lines 896 and 951
- store/projects.ts imports SessionInfo and HermesGateway from @/hermes, workspace-group helpers from @/app/chat/sidebar/projects/workspace-groups, desktop-fs helpers, and i18n translateNow
- session-states.ts covers live-turn tracking (setLiveTurnBackend, isLiveTurnAwaitingEvents, liveTurnVerdict), tile management (patchSessionTile, rekeySessionTile, setZoneParkedTiles), and runtime binding (resetTileRuntimeBindings, unbindTileRuntime)

## Concepts
- session state management
- nanostores atom
- tile lifecycle

## Files
- `apps/desktop/src/store/session-states.ts`
- `apps/desktop/src/store/session.ts`
- `apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
