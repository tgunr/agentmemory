---
type: FileRead
title: Read hermes-client.js utility functions
description: PopClip extension Hermes client library
resource: agentmemory://observation/obs_mxudcau8_0cffa4a8cf85
tags: ["PopClip extension", "Hermes client", "macOS App Transport Security", "Idempotency key", "Bearer token authentication", "URL validation", "fileread"]
timestamp: 2026-12-19T12:03:41.408771+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

Read the Hermes PopClip extension client library, revealing utility functions for endpoint normalization, macOS ATS-compliant URL validation, input resolution from selection or clipboard, idempotency key generation, and HTTP request building with Bearer authentication. This is routine file inspection that surfaces the integration architecture between PopClip and the Hermes API.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
- Tool: read_file, status: ok, duration: 35ms, task_id: f52d0758-1a55-42b6-b0c8-c774d9f69415
- DEFAULT_ENDPOINT = http://127.0.0.1:8642
- Functions include toText, isEnabled, normalizeEndpoint, isLoopbackOrIp, validateEndpoint, resolveInput, newIdempotencyKey, buildSendRequest
- validateEndpoint enforces macOS App Transport Security: http only allowed to loopback or numeric IP hosts
- buildSendRequest constructs POST {base}/v1/runs with Bearer token and Idempotency-Key header
- resolveInput prioritizes text selection, falls back to clipboard when enabled

## Concepts
- PopClip extension
- Hermes client
- macOS App Transport Security
- Idempotency key
- Bearer token authentication
- URL validation

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 3 · Confidence: 1_
