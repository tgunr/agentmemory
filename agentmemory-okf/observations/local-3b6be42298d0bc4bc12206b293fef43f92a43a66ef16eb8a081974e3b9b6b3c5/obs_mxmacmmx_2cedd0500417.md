---
type: CommandRun
title: Inspected expected 404 IPC test and shared exports
description: Post-tool terminal command in the Hermes agent repository
resource: agentmemory://observation/obs_mxmacmmx_2cedd0500417
tags: ["Vitest IPC test", "expected 404 handling", "cloud sign-in sentinel", "preload unwrap", "shared module re-exports", "commandrun"]
timestamp: 2026-12-13T20:17:48.441137+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The terminal command inspected a Vitest test for the hermes:api seam and shared exports to understand how expected 404s are converted without rejecting the invoke. The output was truncated after the beginning of apps/shared/src/index.ts, so the preload and passive-spawn grep results were not visible.

## Facts
- Command changed to ~/.hermes/hermes-agent and read apps/desktop/electron/api-expected-404.test.ts and the first 60 lines of apps/shared/src/index.ts.
- It grepped apps/desktop/electron/preload.ts for unwrapCloudSignInIpc and cloud-signin-ipc, and desktop electron TypeScript files excluding tests for assertNotPassiveSpawn and Passive read.
- api-expected-404.test.ts imports unwrapCloudSignInIpc from ../../shared/src/cloud-signin-ipc, ExpectedApiNotFound from ./api-expected-404, and withCloudSignInSentinel from ./cloud-auth-errors.
- Test helper viaIpc calls unwrapCloudSignInIpc around withCloudSignInSentinel(handler), simulating the main handler, preload unwrap, and renderer-visible result.
- One test verifies an expected 404 with message 404: {"detail":"Session not found"} resolves to { hermesIpc: 'not-found', message } and that viaIpc rejects with an Error whose message matches the original and contains a word-boundary 404.
- Another test verifies remote 200 bodies shaped like sentinels or envelopes stay data, including __hermesCloudSignIn__, __hermesExpected404__, facts plus hermesIpc cloud-signin, hermesIpc not-found with a 404 message, and CloudSignInRequired with __hermesCloudSignIn__.
- apps/shared/src/index.ts re-exports modules including ansi, backend-scope, billing-policy, billing-types, catalog-browse, and catalog-featured; output was truncated before later exports and before grep results.

## Concepts
- Vitest IPC test
- expected 404 handling
- cloud sign-in sentinel
- preload unwrap
- shared module re-exports

## Files
- `apps/desktop/electron/api-expected-404.test.ts`
- `apps/shared/src/index.ts`
- `apps/desktop/electron/preload.ts`

_Importance: 4 · Confidence: 1_
