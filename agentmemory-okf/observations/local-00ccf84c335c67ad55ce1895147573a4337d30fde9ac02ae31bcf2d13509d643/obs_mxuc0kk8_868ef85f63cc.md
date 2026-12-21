---
type: file_write
title: Hermes PopClip extension JavaScript helpers written
description: Plain JS module for PopClip action, testable from Node
resource: agentmemory://observation/obs_mxuc0kk8_868ef85f63cc
tags: ["PopClip extension", "App Transport Security", "idempotency key", "Bearer token authentication", "clipboard fallback", "file_write"]
timestamp: 2026-12-19T11:26:34.520521+00:00
source: agentmemory
session_id: local-00ccf84c335c67ad55ce1895147573a4337d30fde9ac02ae31bcf2d13509d643
importance: 5
confidence: 1
---
# Summary

A plain JavaScript helpers module was written for the Hermes PopClip extension. It avoids PopClip globals so it can be imported and tested from Node as well as PopClip's JavaScript environment. The module handles endpoint validation, input resolution from selection or clipboard, idempotency key generation, and building signed HTTP requests to the Hermes API.

## Facts
- File must not reference the `popclip` or `pasteboard` globals
- Default endpoint is http://127.0.0.1:8642
- Functions include toText, isEnabled, normalizeEndpoint, isLoopbackOrIp, validateEndpoint, resolveInput, newIdempotencyKey, buildSendRequest
- buildSendRequest POSTs to {base}/v1/runs with Bearer token and Idempotency-Key header
- validateEndpoint enforces macOS App Transport Security: http only allowed to loopback or numeric IP
- resolveInput prefers selection, falls back to clipboard when fallback enabled
- Contract referenced: popclip-hermes/INTEGRATION.md task t_1d79f8ff

## Concepts
- PopClip extension
- App Transport Security
- idempotency key
- Bearer token authentication
- clipboard fallback

## Files
- `popclip-hermes/INTEGRATION.md`

_Importance: 5 · Confidence: 1_
