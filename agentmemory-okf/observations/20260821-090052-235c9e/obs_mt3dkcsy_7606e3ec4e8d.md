---
type: discovery
title: Gateway WebSocket URL construction in Hermes desktop bundle
description: Inspected compiled electron-main.mjs for ws URL patterns
resource: agentmemory://observation/obs_mt3dkcsy_7606e3ec4e8d
tags: ["WebSocket gateway", "IPC handler", "auth token query param", "discovery"]
timestamp: 2026-08-21T20:01:21.103995+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Grepped the compiled desktop main process bundle for WebSocket URL construction patterns. Found two sites building ws://127.0.0.1 URLs with port and auth token query param, plus two IPC handlers exposing gateway WS URL resolution to the renderer. The source file is gateway-ws-probe.ts.

## Facts
- Bundle path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- WebSocket URL format: ws://127.0.0.1:${port}/api/ws?token=${encodeURIComponent(authToken)}
- Two construction sites found at lines 24778 and 25070
- IPC handlers registered: hermes:gateway:ws-url (line 26010) and hermes:gateway:ws-url-for (line 26455)
- Source origin referenced: electron/gateway-ws-probe.ts (line 5625)

## Concepts
- WebSocket gateway
- IPC handler
- auth token query param

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
