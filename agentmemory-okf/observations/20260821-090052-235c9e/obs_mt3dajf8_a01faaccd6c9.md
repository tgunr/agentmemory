---
type: CommandRun
title: Found WebSocket URL IPC handlers in electron-main.mjs
description: Searched Hermes desktop app dist for gateway ws-url discovery code
resource: agentmemory://observation/obs_mt3dajf8_a01faaccd6c9
tags: ["IPC handler", "gateway WebSocket URL discovery", "electron main process", "commandrun"]
timestamp: 2026-08-21T19:53:43.121644+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A grep command searched the electron main bundle for gateway WebSocket URL discovery patterns. It located two IPC handlers ("hermes:gateway:ws-url" at line 26010 and "hermes:gateway:ws-url-for" at line 26455) plus a connection.port reference at line 26352, confirming how the desktop app discovers and exposes gateway WebSocket connection details to renderer processes.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- Line 26010: ipcMain6.handle("hermes:gateway:ws-url", async (_event, profile) => {...}) handles WebSocket URL requests
- Line 26352: port: connection.port references connection port in gateway logic
- Line 26455: ipcMain6.handle("hermes:gateway:ws-url-for", async (_event, payload) => {...}) handles ws-url-for requests
- Line 5625 references electron/gateway-ws-probe.ts as a related module

## Concepts
- IPC handler
- gateway WebSocket URL discovery
- electron main process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_
