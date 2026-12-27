---
type: FileRead
title: Read Electron main backend pool and shutdown code
description: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs lines 24780-24829
resource: agentmemory://observation/obs_mt3duszr_82460f376cfd
tags: ["Electron main process", "backend pool management", "WebSocket token authentication", "backend shutdown coordinator", "profile deletion", "fileread"]
timestamp: 2026-08-21T20:09:28.644496+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read a segment of the compiled Electron main process file covering Hermes backend WebSocket session validation, pool-based backend child process management, a backend shutdown coordinator, and the start of profile deletion request handling. This shows how the desktop app establishes local backend connections, tears down pooled backends on exit, and begins processing profile deletion decisions.

## Facts
- File has 27877 total lines and is 919331 bytes; read was truncated at offset 24780, showing 50 lines
- WebSocket probe rejection throws an error when the Hermes backend /api/ws rejects the session token for a profile
- Connection result returns baseUrl, mode "local", source "local", authMode "token", token, profile, wsUrl, last 80 log lines, and window state
- poolStopper is created via createPoolStopper with backendPool, stopBackendChild2, and waitForBackendExit
- stopPoolBackend, teardownPoolBackendAndWait, and stopAllPoolBackends manage pooled backend child processes
- backendShutdown is a coordinator that invalidates connection state, stops the primary backend, stops all pool backends, clears the idle reaper, and waits for exit
- exitAfterBackendShutdown runs backendShutdown then calls app2.exit(code)
- prepareProfileDeleteRequest begins profile deletion handling using decideProfileDeleteAction with checks for default profile and PROFILE_NAME_RE2 validity

## Concepts
- Electron main process
- backend pool management
- WebSocket token authentication
- backend shutdown coordinator
- profile deletion

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
