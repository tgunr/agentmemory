---
type: CommandRun
title: Inspected hermes:api IPC handler in Electron main process
description: Searched electron/main.ts for the hermes:api ipcMain.handle registration and surrounding logic
resource: agentmemory://observation/obs_mxm9oo8q_4b1e67bd4b65
tags: ["Electron IPC", "ipcMain.handle", "profile deletion gate", "hermes:api", "commandrun"]
timestamp: 2026-12-13T19:59:10.778683+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Ran a grep command to locate and inspect the hermes:api IPC handler in electron/main.ts. The output revealed the handler wraps requests with profile deletion gating logic and custom error handling that suppresses Electron logging for expected 404 probe failures while still logging genuine failures. This matters because it shows how the desktop app coordinates profile mutations with renderer reconnects and controls error surface exposure.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- ipcMain.handle('hermes:api', withCloudSignInSentinel(async (_event, request) => { found at line 15336
- Handler manages a profile deletion gate for both profile deletes and renames to prevent backend respawn races (#45474)
- Deleting profiles route through dispatchConnectionScopedProfileDelete with profileDeletionGate.acquire
- Non-mutating requests fall through to handleHermesApiRequest(request)
- Error handling throws ExpectedApiNotFound for 404s to bypass Electron's full-stack logging noise; other errors persist via rememberLog and flushDesktopLogBufferSync

## Concepts
- Electron IPC
- ipcMain.handle
- profile deletion gate
- hermes:api

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
