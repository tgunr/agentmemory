---
type: CommandRun
title: Add PassiveColdError handling for passive cloud reads
description: Patched desktop Electron files to classify cold backend reads separately from logged errors
resource: agentmemory://observation/obs_mxmad7r9_e05a99e792d9
tags: ["PassiveColdError", "error classification", "Electron main process", "IPC envelope", "cloud sign-in", "background read", "commandrun"]
timestamp: 2026-12-13T20:18:15.813177+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

A Python heredoc script patched several desktop Electron source files to introduce a dedicated passive-cold error type. This lets background reads that cannot be served by a warm backend be treated as expected and propagated as a cold response rather than logged as errors. The change spans error definition, IPC mapping, and main-process handling.

## Facts
- Added PassiveColdError class extending Error with readonly passiveCold = true and constructor setting name to PassiveColdError in apps/desktop/electron/host-backend-singleton.ts
- Added isPassiveColdError(error: unknown): boolean checking instanceof PassiveColdError, a passiveCold property equal to true, or an Error message starting with 'Passive read:'
- Changed the passive backend miss throw from new Error(`Passive read: no warm backend for "${poolKey}"`) to new PassiveColdError(...) in apps/desktop/electron/host-backend-singleton.ts
- Updated apps/desktop/electron/cloud-auth-errors.ts to import ipcCold from '../../shared/src/cloud-signin-ipc' and isPassiveColdError from './host-backend-singleton'
- Added a branch in cloud-auth-errors.ts returning ipcCold(error.message) when isPassiveColdError(error) is true, after the isExpectedApiNotFound branch
- Updated apps/desktop/electron/main.ts to import assertNotPassiveSpawn, isPassiveColdError, and PassiveColdError, and to throw PassiveColdError for unconfirmed Cloud machine awake state
- Added logic in main.ts to rethrow passive-cold errors after ExpectedApiNotFound handling so withCloudSignInSentinel can return the cold envelope

## Concepts
- PassiveColdError
- error classification
- Electron main process
- IPC envelope
- cloud sign-in
- background read

## Files
- `apps/desktop/electron/host-backend-singleton.ts`
- `apps/desktop/electron/cloud-auth-errors.ts`
- `apps/desktop/electron/main.ts`

_Importance: 7 · Confidence: 1_
