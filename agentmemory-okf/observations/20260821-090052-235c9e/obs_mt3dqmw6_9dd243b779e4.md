---
type: FileRead
title: Read backend pool connection logic in electron-main.mjs
description: Lines 24466-24505 of 27877 lines
resource: agentmemory://observation/obs_mt3dqmw6_9dd243b779e4
tags: ["backend pool management", "connection registry", "electron main process", "local profile routing", "LRU eviction", "fileread"]
timestamp: 2026-08-21T20:06:14.113678+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read a segment of the electron main process dist file showing connection backend management logic. The code implements a registry-backed backend pool for desktop connections, handling local profile routing, connection reuse, LRU eviction, and WSL bridge profile state. This reveals how desktop connections are pooled and managed in the Hermes agent.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- File size: 919331 bytes, total lines: 27877
- Read offset: 24466, limit: 40, showing lines 24466-24505
- Content shows ensureRegistryBackend function managing registry backends
- Code handles local connection profiles, backend pooling, and LRU eviction
- References POOL_MAX_BACKENDS, backendPool, poolStopper, profileDeletionGate
- Calls ensureBackend when local route has delegate, otherwise reuses existing backend
- File truncated, hint suggests continuing at offset 24506

## Concepts
- backend pool management
- connection registry
- electron main process
- local profile routing
- LRU eviction

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
