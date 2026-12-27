---
type: FileRead
title: Read bundled electron-main.mjs around probeGatewayWebSocket
description: Inspecting built gateway WebSocket probe code in desktop dist
resource: agentmemory://observation/obs_mt3dkkim_0c729b9d9d2b
tags: ["WebSocket probe", "Electron desktop app", "gateway connection readiness", "fileread"]
timestamp: 2026-08-21T20:01:31.098819+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Read a slice of the bundled desktop electron main script to inspect the gateway WebSocket probe implementation. It defines probeGatewayWebSocket with 10s connect timeout and 750ms ready grace, optional headers, timer cleanup, and a settled guard to resolve once.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- Bundled/minified file, 27877 lines, ~919KB
- Read window: lines 5625-5674 (offset 5625, limit 50)
- Contains probeGatewayWebSocket (source: electron/gateway-ws-probe.ts)
- DEFAULT_CONNECT_TIMEOUT_MS = 10000 (1e4)
- DEFAULT_READY_GRACE_MS = 750
- Function accepts wsUrl and options (WebSocketImpl, connectTimeoutMs, readyGraceMs, headers)
- Returns { ok: false, reason } when WebSocketImpl is not a function
- Uses optional headers passed to WebSocket constructor; clears connect/grace timers on finish
- Socket is closed on finish; result resolved once via settled guard

## Concepts
- WebSocket probe
- Electron desktop app
- gateway connection readiness

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
