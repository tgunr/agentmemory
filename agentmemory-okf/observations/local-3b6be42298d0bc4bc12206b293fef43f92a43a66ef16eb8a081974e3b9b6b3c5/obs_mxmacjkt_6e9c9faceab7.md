---
type: Search
title: Searched cloud sign-in IPC and ExpectedApiNotFound references
description: Desktop app repo grep for unwrapCloudSignInIpc and IPC not-found sentinel handling
resource: agentmemory://observation/obs_mxmacjkt_6e9c9faceab7
tags: ["cloud sign-in IPC", "unwrapCloudSignInIpc", "Electron IPC error handling", "ExpectedApiNotFound", "ipcNotFound", "TypeScript tests", "search"]
timestamp: 2026-12-13T20:17:44.477366+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

The agent searched the desktop app repository to trace cloud sign-in IPC unwrapping and the classified not-found IPC error path. Results show unwrapCloudSignInIpc appears across tests, preload, and shared entrypoints, while ExpectedApiNotFound is handled by converting to ipcNotFound in cloud auth error mapping. This helps diagnose how cloud sign-in IPC failures are surfaced and tested.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop and searched TypeScript and TSX files for unwrapCloudSignInIpc and for ipcNotFound or ExpectedApiNotFound while excluding node_modules and dist.
- unwrapCloudSignInIpc references were found in five test files: src/app/gateway/hooks/primary-reauth-notice.test.ts, src/app/gateway/hooks/use-gateway-boot-wake-recovery.test.tsx, src/app/session/hooks/use-session-list-actions.test.tsx, src/lib/browser-cloud-open.test.ts, and src/store/gateway-cloud-wake.test.ts.
- Additional unwrapCloudSignInIpc references were found in electron/api-expected-404.test.ts, electron/preload.ts, ../shared/src/index.ts, and ../shared/src/cloud-signin-ipc.ts.
- ExpectedApiNotFound is exported from electron/api-expected-404.ts and paired with an isExpectedApiNotFound type guard; electron/api-expected-404.test.ts exercises rejection with ExpectedApiNotFound through viaIpc.
- electron/main.ts imports ExpectedApiNotFound and throws it at line 15381 while wrapping an error message, and electron/cloud-auth-errors.ts imports ipcNotFound and isExpectedApiNotFound and returns ipcNotFound(error.message) when the error matches ExpectedApiNotFound around lines 235-236.
- The search command completed with exit code 0 and no error.

## Concepts
- cloud sign-in IPC
- unwrapCloudSignInIpc
- Electron IPC error handling
- ExpectedApiNotFound
- ipcNotFound
- TypeScript tests

## Files
- `src/app/gateway/hooks/primary-reauth-notice.test.ts`
- `src/app/gateway/hooks/use-gateway-boot-wake-recovery.test.tsx`
- `src/app/session/hooks/use-session-list-actions.test.tsx`
- `src/lib/browser-cloud-open.test.ts`
- `src/store/gateway-cloud-wake.test.ts`
- `electron/api-expected-404.test.ts`
- `electron/preload.ts`
- `electron/main.ts`
- `electron/api-expected-404.ts`
- `electron/cloud-auth-errors.ts`
- `../shared/src/index.ts`
- `../shared/src/cloud-signin-ipc.ts`

_Importance: 2 · Confidence: 1_
