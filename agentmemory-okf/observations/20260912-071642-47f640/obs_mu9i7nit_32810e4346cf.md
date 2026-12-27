---
type: Search
title: Found readFileText IPC handler in Electron app
description: Searched for readFileText usage in electron/ directory
resource: agentmemory://observation/obs_mu9i7nit_32810e4346cf
tags: ["Electron IPC", "preload script", "ipcMain.handle", "ipcRenderer.invoke", "hermes:readFileText", "search"]
timestamp: 2026-09-20T07:37:45.938584+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

Searched the Electron desktop app for readFileText references. Found the preload script exposes readFileText to the renderer via IPC invoke, and main.ts handles the 'hermes:readFileText' channel. A comment notes this is the preview read that silently truncates, which is relevant for understanding file preview behavior.

## Facts
- electron/preload.ts:316 exposes readFileText via ipcRenderer.invoke('hermes:readFileText', filePath)
- electron/main.ts:16815 handles 'hermes:readFileText' with ipcMain.handle
- electron/main.ts:16844 comments that hermes:readFileText is the preview read and silently truncates
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop

## Concepts
- Electron IPC
- preload script
- ipcMain.handle
- ipcRenderer.invoke
- hermes:readFileText

## Files
- `electron/preload.ts`
- `electron/main.ts`

_Importance: 4 · Confidence: 1_
