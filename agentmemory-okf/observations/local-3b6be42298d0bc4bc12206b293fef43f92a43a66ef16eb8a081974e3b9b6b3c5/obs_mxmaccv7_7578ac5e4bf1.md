---
type: CommandRun
title: Cloud sign-in IPC envelope contract in shared desktop code
description: Inspected shared Electron IPC refusal and error shape for Hermes Cloud sign-in.
resource: agentmemory://observation/obs_mxmaccv7_7578ac5e4bf1
tags: ["Electron IPC", "Cloud sign-in", "contextBridge", "IPC sentinel", "structured rejection", "TypeScript", "commandrun"]
timestamp: 2026-12-13T20:17:35.779823+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

The command inspected the shared Electron IPC contract for Hermes Cloud sign-in and looked for related not-found handling. The contract keeps refused login and expected missing-channel cases as structured envelopes or rejections rather than text, which preserves remote payload data across contextBridge. This matters for reliable renderer handling of refused Nous login.

## Facts
- Ran a terminal command in ~/.hermes/hermes-agent/apps/desktop that read ../../apps/shared/src/cloud-signin-ipc.ts and grepped for ipc-not-found, ipcNotFound, and NOT_FOUND in preload/src/electron TypeScript files.
- The shared module defines CLOUD_SIGNIN_IPC_KEY as '__hermesCloudSignIn__' and CloudSignInIpcFacts with string fields connectionId, detail, and reason.
- HermesIpcResult is a union with three variants: hermesIpc 'ok' carrying the response value, 'not-found' carrying a message, and 'cloud-signin' carrying facts; not-found represents an expected 404.
- CloudSignInIpcRejection carries the facts under CLOUD_SIGNIN_IPC_KEY plus a message and name 'CloudSignInRequired'.
- Helpers include ipcOk, ipcNotFound, cloudSignInIpcSentinel, cloudSignInIpcFacts, and unwrapCloudSignInIpc; cloudSignInIpcFacts validates the rejection name and string fact fields.
- The design comment states main handlers always resolve an envelope, preload unwraps only the envelope variant so remote data shape is preserved, a plain object survives contextBridge while an Error's own fields do not, and the renderer types refusals via cloudSignInRefusalOf in src/lib/browser-transport.ts.
- Tool output was truncated partway through the body of unwrapCloudSignInIpc, so later implementation details are not visible in the capture.

## Concepts
- Electron IPC
- Cloud sign-in
- contextBridge
- IPC sentinel
- structured rejection
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/shared/src/cloud-signin-ipc.ts`

_Importance: 7 · Confidence: 1_
