---
type: CommandRun
title: Electron preload exposes hermesDesktop bridge
description: grep on contextBridge.exposeInMainWorld in desktop app preload
resource: agentmemory://observation/obs_mu9mjkiu_70e1b353d666
tags: ["Electron preload script", "contextBridge.exposeInMainWorld", "IPC renderer bridge", "commandrun"]
timestamp: 2026-09-20T09:39:00.387449+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal grep searched for contextBridge.exposeInMainWorld usage in the Electron preload script and found the hermesDesktop bridge at line 18, exposing glass and translucency support booleans to the renderer process. This defines the IPC boundary between main and renderer for desktop translucency features.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/electron/preload.ts
- Line 18: contextBridge.exposeInMainWorld('hermesDesktop', {...})
- Exposes glassSupported (from translucencySupport?.glass === true)
- Exposes translucencySupported (from translucencySupport?.translucency === true)
- Comment indicates app may have been started with --local launch flag

## Concepts
- Electron preload script
- contextBridge.exposeInMainWorld
- IPC renderer bridge

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/preload.ts`

_Importance: 5 · Confidence: 1_
