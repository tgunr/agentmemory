---
type: FileRead
title: Read host-backend-singleton.ts
description: Inspecting backend multiplexing logic for Desktop
resource: agentmemory://observation/obs_mxm9jrxr_ddeff6eb7b1b
tags: ["backend multiplexing", "process pooling", "profile scoping", "singleton pattern", "electron host backend", "fileread"]
timestamp: 2026-12-13T19:55:22.287823+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 7
confidence: 1
---
# Summary

I read the `host-backend-singleton.ts` file to understand how the Hermes Desktop architecture handles backend processes. The file confirms a transition from per-profile backends to a single shared host backend, with specific logic to prevent multiple local spawns unless isolated.

## Facts
- The system implements a multiplex-only backend for Desktop where one `hermes serve` process serves all local profiles.
- Profiles resolve onto the same host backend using a `profile` argument for scoping.
- `HERMES_DESKTOP_ISOLATED_BACKEND=1` acts as an escape hatch to allow a private backend per app.
- The `sharesHostBackend` function determines if a profile should use the shared host backend or a legacy pooled descriptor.
- `SecondLocalBackendError` is thrown if a second local backend is attempted to be started.

## Concepts
- backend multiplexing
- process pooling
- profile scoping
- singleton pattern
- electron host backend

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/host-backend-singleton.ts`

_Importance: 7 · Confidence: 1_
