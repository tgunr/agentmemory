---
type: FileRead
title: Read project creation RPC handler in projects.ts
description: Lines 767-786 of 1215 in desktop store projects.ts
resource: agentmemory://observation/obs_msacp1hp_37062c783b78
tags: ["RPC client-server communication", "Non-optimistic state update", "Project store state management", "Backend capability detection and fallback", "fileread"]
timestamp: 2026-08-01T12:31:41.001102+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 3
confidence: 1
---
# Summary

Read lines 767-786 of projects.ts, revealing a non-optimistic project creation flow that awaits an RPC call before applying the server's row into the cached list and tree. On a missing RPC method error, it disables RPC availability and throws a stale backend error, then marks RPC success. This establishes the error-handling and cache-update pattern for project mutations in the desktop store.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- Total file: 1215 lines, 41292 bytes
- Lines 767-786 show project creation applying server row after successful RPC
- Error handling: isMissingRpcMethod sets $projectsRpcAvailable to false and throws projectsStaleBackendError
- markProjectsRpcSuccess() is called after the try/catch block
- Update is not optimistic because create awaits the RPC first, so nothing to roll back
- Server row is applied into cached list + tree at once after RPC succeeds

## Concepts
- RPC client-server communication
- Non-optimistic state update
- Project store state management
- Backend capability detection and fallback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
