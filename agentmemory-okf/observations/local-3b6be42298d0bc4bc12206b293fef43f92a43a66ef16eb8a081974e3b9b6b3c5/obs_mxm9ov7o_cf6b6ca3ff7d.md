---
type: FileRead
title: Read api-expected-404.ts defining ExpectedApiNotFound seam
description: Tool read_file on electron api-expected-404.ts returned successfully
resource: agentmemory://observation/obs_mxm9ov7o_cf6b6ca3ff7d
tags: ["ExpectedApiNotFound error seam", "ipcMain.handle error handling", "cloud-signin IPC envelope", "session resolution probe ladder", "fileread"]
timestamp: 2026-12-13T19:59:19.812719+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

The agent read api-expected-404.ts, which documents and implements the hermes:api expected-404 seam. Electron logs a stack trace for every rejected ipcMain.handle invoke with no opt-out, so the handler throws ExpectedApiNotFound for expected 404 rungs in session resolution, bypassing Electron's logging while the renderer still sees the same rejection via the cloud-signin IPC envelope. This prevents noisy terminal stack traces for normal probe-ladder outcomes.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/electron/api-expected-404.ts
- Defines ExpectedApiNotFound class extending Error with expectedApiNotFound = true marker
- Defines isExpectedApiNotFound(error: unknown) type guard using instanceof check
- ExpectedApiNotFound is thrown for deliberate 404 outcomes in session resolution probe ladder (cache -> active backend -> each other profile)
- IPC envelope withCloudSignInSentinel in apps/shared/src/cloud-signin-ipc.ts resolves it as not-found variant; preload rethrows as ordinary Error with 404: <body> message
- Read completed in 12 ms with no error; file is 1174 bytes, 23 lines, not truncated

## Concepts
- ExpectedApiNotFound error seam
- ipcMain.handle error handling
- cloud-signin IPC envelope
- session resolution probe ladder

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/api-expected-404.ts`

_Importance: 2 · Confidence: 1_
