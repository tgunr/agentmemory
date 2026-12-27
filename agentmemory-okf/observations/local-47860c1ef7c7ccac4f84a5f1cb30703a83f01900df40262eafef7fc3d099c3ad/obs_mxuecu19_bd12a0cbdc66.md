---
type: FileRead
title: Read hermes.js PopClip entry point
description: Thin async entry point for Hermes PopClip extension
resource: agentmemory://observation/obs_mxuecu19_bd12a0cbdc66
tags: ["PopClip extension", "JavaScript action entry point", "Idempotency-Key", "axios HTTP client", "fileread"]
timestamp: 2026-12-19T12:32:05.901077+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 5
confidence: 1
---
# Summary

Read the Hermes PopClip extension's main entry point. It is a thin async wrapper around lib/hermes-client.js, orchestrating text capture, settings validation, request building with an idempotency key, axios-based network call, and mode-specific handling including an "ask" reply path. Failures surface via popclip.showText without overwriting user text.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js
- Thin entry point; all reusable logic lives in ./lib/hermes-client.js
- Flow: capture text (selection or clipboard fallback) -> validate settings -> POST to Hermes -> success or actionable error
- Requires axios 1.12.x bundled by PopClip; needs network entitlement declared in Config.plist
- Key functions: captureText, readSettings, reportFailure, main
- Settings validated: endpoint (normalizeEndpoint/validateEndpoint), apiKey (secret, keychain)
- Options used: endpoint, apiKey, clipboardFallback, stripWhitespace, mode, timeoutSeconds
- Large text warning threshold via LARGE_TEXT_WARNING_CHARS
- One Idempotency-Key per invocation via buildRequest
- Modes include "ask" handled via readAskReply
- Contract reference: popclip-hermes/INTEGRATION.md (task t_1d79f8ff); implementation task t_910c8483

## Concepts
- PopClip extension
- JavaScript action entry point
- Idempotency-Key
- axios HTTP client

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js`
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 5 · Confidence: 1_
