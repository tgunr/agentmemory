---
type: Search
title: Gateway WS URL IPC handlers in electron-main.mjs
description: Located IPC handler registrations for hermes:gateway:ws-url and hermes:gateway:ws-url-for
resource: agentmemory://observation/obs_mt3dk0uv_ff72fcd00446
tags: ["IPC handler", "gateway WebSocket URL", "Electron main process", "search"]
timestamp: 2026-08-21T20:01:05.618296+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Searched the compiled electron-main bundle for gateway WebSocket URL handling. Found two IPC handlers: "hermes:gateway:ws-url" (takes a profile argument) and "hermes:gateway:ws-url-for" (takes a payload argument). These are the integration points for resolving gateway WebSocket URLs from the desktop main process.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- Line 26010: ipcMain6.handle("hermes:gateway:ws-url", async (_event, profile) => {
- Line 26455: ipcMain6.handle("hermes:gateway:ws-url-for", async (_event, payload) => {
- Search pattern: "hermes:gateway:ws-url|getGatewayWsUrl"
- Only two matches found, both are IPC handler registrations

## Concepts
- IPC handler
- gateway WebSocket URL
- Electron main process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
