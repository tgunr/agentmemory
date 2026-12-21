---
type: CommandRun
title: Inspected cloud auth error handlers and IPC sentinel logic
description: electron/cloud-auth-errors.ts lines 200-275 and cloud-signin-ipc.ts grep
resource: agentmemory://observation/obs_mxm9ox4l_e19b749eff7e
tags: ["IPC sentinel pattern", "cloud sign-in error handling", "expected-not-found", "Hermes IPC", "commandrun"]
timestamp: 2026-12-13T19:59:22.293131+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The agent inspected error-handling code in the Hermes desktop app, focusing on cloud discovery unavailable errors and the IPC sentinel wrapper that distinguishes normal results, refused Nous logins, and expected 404s. This matters because it reveals how boot failures that require a new sign-in are detected and surfaced without retrying.

## Facts
- Command read electron/cloud-auth-errors.ts lines 200-275 and searched for expected-not-found variants across apps/shared/src/cloud-signin-ipc.ts, src/, and electron/
- Found cloudDiscoveryUnavailableError factory sets cloudDiscoveryUnavailable=true and optional cause
- Found isCloudDiscoveryUnavailable type guard checking the cloudDiscoveryUnavailable flag
- Found withCloudSignInSentinel wraps handlers returning ipcOk, sentinel on cloud sign-in required, ipcNotFound on expected API not found, otherwise rethrows
- Found needsNewSignIn returns true for reauth or cloud sign-in required errors
- Command exited with code 0 and no error

## Concepts
- IPC sentinel pattern
- cloud sign-in error handling
- expected-not-found
- Hermes IPC

## Files
- `electron/cloud-auth-errors.ts`
- `apps/shared/src/cloud-signin-ipc.ts`
- `src/`
- `electron/`

_Importance: 4 · Confidence: 1_
