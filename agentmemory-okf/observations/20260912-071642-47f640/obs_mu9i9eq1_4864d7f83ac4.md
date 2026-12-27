---
type: CommandRun
title: Read src/sdk/index.ts state export and timeouts
description: Terminal sed extraction of lines 320-360 and 640-700 from desktop SDK
resource: agentmemory://observation/obs_mu9i9eq1_4864d7f83ac4
tags: ["readonlyAtom state export", "session hydration timeout", "computed derived state", "local connection mode handling", "commandrun"]
timestamp: 2026-09-20T07:39:07.848332+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Extracted source code from the desktop SDK to inspect session state projection and hydration timeout constants. The output reveals how local-mode connections are surfaced as the active connection and lists the readonlyAtom state exports used by consumers for session focus, busy status, and connection ownership.

## Facts
- File read: ~/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts via terminal sed commands
- DEFAULT_SESSION_HYDRATION_TIMEOUT_MS = 20_000 ms for ordinary session opens
- BOT_CHAT_SESSION_HYDRATION_TIMEOUT_MS = 60_000 ms for cold Bot profiles with one retry
- $activeConnectionId returns 'local' for mode:'local' connections instead of null
- State export readonlyAtoms include: activeSessionId, awaitingResponse, busy, busyBySession, connectionId, cwd, focusedSessionId, focusedSessionOwner, focusedSessionProfile, focusedStoredSessionId
- Window resize listener calls $viewport.set(readViewport()) and $narrowViewport.listen(refresh)

## Concepts
- readonlyAtom state export
- session hydration timeout
- computed derived state
- local connection mode handling

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/sdk/index.ts`

_Importance: 4 · Confidence: 1_
