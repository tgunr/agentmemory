---
type: CommandRun
title: Grep for cloud sign-in error handling patterns in electron code
description: Searched electron/*.ts for ExpectedApiNotFound, withCloudSignInSentinel, isNotFoundApiError references
resource: agentmemory://observation/obs_mxm9orxj_0a07d844a24c
tags: ["cloud sign-in error sentinel pattern", "IPC handler error wrapping", "Electron main process", "withCloudSignInSentinel", "commandrun"]
timestamp: 2026-12-13T19:59:15.559292+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal grep command located all usages of cloud sign-in error sentinel types across the Electron main process. The pattern shows ExpectedApiNotFound is a domain error class, withCloudSignInSentinel wraps IPC handlers to catch auth errors, isNotFoundApiError detects 404-style errors, and main.ts wires them together so renderer-side calls receive proper rejection handling instead of raw message text.

## Facts
- electron/api-expected-404.ts defines ExpectedApiNotFound error class and isExpectedApiNotFound type guard
- electron/cloud-auth-errors.ts defines withCloudSignInSentinel higher-order function and imports isExpectedApiNotFound
- electron/profile-session-routing.ts defines isNotFoundApiError function at line 1909
- electron/main.ts imports all three and uses withCloudSignInSentinel to wrap IPC handlers: hermes:connection, hermes:connection:for, hermes:api
- In main.ts line 15380-15381, isNotFoundApiError checks convert errors to ExpectedApiNotFound throws
- Command ran in ~/.hermes/hermes-agent/apps/desktop with exit code 0 and 327ms duration

## Concepts
- cloud sign-in error sentinel pattern
- IPC handler error wrapping
- Electron main process
- withCloudSignInSentinel

## Files
- `electron/api-expected-404.ts`
- `electron/cloud-auth-errors.ts`
- `electron/main.ts`
- `electron/profile-session-routing.ts`

_Importance: 5 · Confidence: 1_
