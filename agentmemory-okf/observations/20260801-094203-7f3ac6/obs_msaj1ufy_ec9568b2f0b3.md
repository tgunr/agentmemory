---
type: FileRead
title: Read use-statusbar-items.tsx
description: Inspecting status bar item logic and state selection
resource: agentmemory://observation/obs_msaj1ufy_ec9568b2f0b3
tags: ["React hooks", "state selection optimization", "subagent monitoring", "session management", "re-render optimization", "fileread"]
timestamp: 2026-08-01T15:29:36.075076+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

The user is examining the implementation of the status bar items hook. The code reveals how the UI synchronizes with the active session, manages subagent status visibility, and uses granular selectors to prevent performance degradation during high-frequency state updates (like message deltas).

## Facts
- The hook uses `useStoreSelector` to minimize re-renders by selecting specific fields from `$focusedSessionState`.
- Status bar items track a "focused session" which can be the primary session or an interacted tile.
- Subagent counts (running/failed) are aggregated across all sessions using `activeSubagentCount` and `failedSubagentCount`.
- The component monitors several system states: `terminalShowing`, `primaryBusy`, `gatewayRestarting`, and `backendUpdateStatus`.
- A performance optimization is noted: `$focusedSessionState` republishes frequently, so specific selectors are used to bail out of re-renders.

## Concepts
- React hooks
- state selection optimization
- subagent monitoring
- session management
- re-render optimization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
