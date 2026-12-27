---
type: file_write
title: Add passive-cold.test.ts covering cold-read envelope handling
description: Wrote electron/passive-cold.test.ts in apps/desktop to test unwrapping of PassiveColdError via withCloudSignInSentinel/unwrapCloudSignInIpc
resource: agentmemory://observation/obs_mxmadc2w_062dec2ba876
tags: ["vitest", "Electron IPC", "cloud sign-in sentinel", "PassiveColdError", "cold read envelope", "node:assert/strict", "file_write"]
timestamp: 2026-12-13T20:18:21.416003+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A new vitest spec was created to pin down behavior of the cloud sign-in IPC error handling for passive cold reads. The tests verify that PassiveColdError (and plain Errors with the same message) are unwrapped into a { hermesIpc: 'cold', message } envelope while still rejecting when passed through unwrapCloudSignInIpc, and that a genuine remote response mimicking that envelope is preserved as data.

## Facts
- Test file created at /Users/davec/.hermes/hermes-agent/apps/desktop/electron/passive-cold.test.ts via heredoc in terminal, exit code 0, output "written".
- Imports: assert from 'node:assert/strict', test from 'vitest', unwrapCloudSignInIpc from '../../shared/src/cloud-signin-ipc', PassiveColdError from './host-backend-singleton', withCloudSignInSentinel from './cloud-auth-errors'.
- Covers a passive read (machine-version fan-out at boot) before any socket to that machine exists, where main must answer with envelope instead of rejecting/printing stack (issue #103375-adjacent).
- Test 1: PassiveColdError rejection through withCloudSignInSentinel resolves to { hermesIpc: 'cold', message }, and via unwrapCloudSignInIpc still rejects with an Error whose message equals the original message.
- Test 2: a plain Error with the same passive-read message (pre-class call sites) takes the same cold path and resolves to the same envelope; message uses "conn:pve::default".
- Test 3: a remote 200 body shaped like the cold envelope { hermesIpc: 'cold', message: '...' } must be treated as data and returned unchanged.
- Shared helper: viaIpc wraps a handler in withCloudSignInSentinel then passes result through unwrapCloudSignInIpc.

## Concepts
- vitest
- Electron IPC
- cloud sign-in sentinel
- PassiveColdError
- cold read envelope
- node:assert/strict

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/passive-cold.test.ts`

_Importance: 5 · Confidence: 1_
