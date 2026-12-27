---
type: FileRead
title: Read Hermes PopClip extension entry point hermes.js
description: PopClip JavaScript action scaffold in workspace t_910c8483
resource: agentmemory://observation/obs_mxudgh66_07abae0586d0
tags: ["PopClip JavaScript action", "hermes-client.js transport layer", "API key secret option", "429/503 single-retry rule", "fileread"]
timestamp: 2026-12-19T12:06:56.238863+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

Read the Hermes PopClip action entry point hermes.js, which is a thin JavaScript scaffold that resolves input text, validates the configured endpoint, requires an API key, builds a send request via lib/hermes-client.js, but does not yet send it. The actual transport, retry logic, and response mapping are pending implementation under task t_910c8483 per INTEGRATION.md sections 5 and 6.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js
- File is 52 lines, 1763 bytes, not truncated
- Imports from ./lib/hermes-client.js: normalizeEndpoint, validateEndpoint, resolveInput, buildSendRequest, redactedSummary
- Resolves text from popclip.selection with optional clipboard fallback
- Validates endpoint and requires API key from popclip.options
- Builds send request via buildSendRequest but does not send it yet (TODO t_910c8483)
- Prints redacted summary and shows scaffold status text
- Contract documented in popclip-hermes/INTEGRATION.md (task t_1d79f8ff)
- Send implementation TODO references INTEGRATION.md sections 5 and 6, 429/503 single-retry rule

## Concepts
- PopClip JavaScript action
- hermes-client.js transport layer
- API key secret option
- 429/503 single-retry rule

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js`

_Importance: 5 · Confidence: 1_
