---
type: CommandRun
title: Inspected electron-preload.js hermesIpc handling in Hermes desktop app
description: Ran grep and Python snippet in Hermes.app dist directory
resource: agentmemory://observation/obs_mxmauaq4_28cabdbeb2a7
tags: ["Electron preload script", "contextBridge.exposeInMainWorld", "ipcRenderer.sendSync", "hermesIpc", "CloudSignInRequired", "commandrun"]
timestamp: 2026-12-13T20:31:32.812782+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command inspected electron-preload.js in the Hermes desktop app distribution to understand hermesIpc handling and the exposed desktop API surface. The preload enforces cloud sign-in state via hermesIpc values ("ok", "not-found", "cold") in unwrapCloudSignInIpc, and exposes a hermesDesktop bridge through contextBridge with translucency, windowing, feature flags, skin, and UI preferences backed by synchronous IPC calls.

## Facts
- Command executed in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- Grep found 3 hermesIpc references: "not-found", "cold", "ok"
- unwrapCloudSignInIpc function returns e.value if hermesIpc==="ok", otherwise throws CloudSignInRequired error or rethrows
- Preload uses ipcRenderer.sendSync for hermes:translucency:support, hermes:hud:windowing, hermes:feature-flags, hermes:skin:local, hermes:ui-preferences:snapshot
- hermesDesktop object exposed via contextBridge.exposeInMainWorld with glassSupported, translucencySupported, localMod properties

## Concepts
- Electron preload script
- contextBridge.exposeInMainWorld
- ipcRenderer.sendSync
- hermesIpc
- CloudSignInRequired

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-preload.js`

_Importance: 5 · Confidence: 1_
