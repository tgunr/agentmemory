---
type: FileRead
title: Read wiring.tsx session wiring logic
description: Lines 220-269 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx
resource: agentmemory://observation/obs_ms686sip_d8a8eae3b4c4
tags: ["React custom hooks", "session state management", "useCallback", "TypeScript", "fileread"]
timestamp: 2026-07-29T15:14:26.398980+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

Read a section of wiring.tsx showing how React custom hooks compose session state, gateway requests, session list actions, and CWD actions. The code defines updateActiveSessionRuntimeInfo to persist branch and cwd into session state, then wires it into useCwdActions. The file is truncated and requires offset=270 to continue reading.

## Facts
- File has 1092 total lines and 41275 bytes; read returned lines 220-269
- useSessionStateCache destructures getRuntimeIdForStoredSession, resetViewSync, runtimeIdByStoredSessionIdRef, selectedStoredSessionIdRef, sessionStateByRuntimeIdRef, syncSessionStateToView, updateSessionState
- useGatewayRequest provides connectionRef, gateway, gatewayRef, requestGateway
- useSessionListActions provides loadMoreMessagingForPlatform, loadMoreSessions, loadMoreSessionsForProfile, refreshCronJobs, refreshMessagingSessions, refreshSessions
- updateActiveSessionRuntimeInfo callback updates session branch and cwd via updateSessionState using activeSessionIdRef
- useCwdActions is wired with activeSessionIdRef, updateActiveSessionRuntimeInfo, and requestGateway to expose refreshProjectBranch
- Output is truncated; hint indicates continuation at offset=270

## Concepts
- React custom hooks
- session state management
- useCallback
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/wiring.tsx`

_Importance: 3 · Confidence: 1_
