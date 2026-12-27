---
type: FileRead
title: Read hermes-client.js helper module
description: Hermes PopClip extension reusable helpers at /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
resource: agentmemory://observation/obs_mxudddkr_4f8aceecaab6
tags: ["PopClip extension helper module", "idempotency key", "App Transport Security endpoint validation", "fileread"]
timestamp: 2026-12-19T12:04:31.611313+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

Read the Hermes PopClip extension's shared client helper file. It provides URL normalization, endpoint validation with App Transport Security rules, input resolution from selection or clipboard fallback, and idempotency key generation, designed to run in both Node and PopClip without extension globals.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
- Module is plain strict-mode JavaScript, must not reference popclip or pasteboard globals so it can be imported and tested from Node
- Exports helpers: toText, isEnabled, normalizeEndpoint, isLoopbackOrIp, validateEndpoint, resolveInput, newIdempotencyKey, and a send request builder (truncated)
- validateEndpoint enforces http only to loopback/IP or https per macOS App Transport Security
- Contract referenced: popclip-hermes/INTEGRATION.md (task t_1d79f8ff)

## Concepts
- PopClip extension helper module
- idempotency key
- App Transport Security endpoint validation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 4 · Confidence: 1_
