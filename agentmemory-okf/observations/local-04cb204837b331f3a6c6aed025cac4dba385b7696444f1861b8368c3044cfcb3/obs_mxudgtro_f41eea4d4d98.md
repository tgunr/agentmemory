---
type: file_write
title: Wrote Hermes PopClip action entry point
description: post_tool_call hook, task f52d0758-1a55-42b6-b0c8-c774d9f69415
resource: agentmemory://observation/obs_mxudgtro_f41eea4d4d98
tags: ["PopClip JavaScript action", "Hermes client integration", "Idempotency-Key", "ask mode reply handling", "file_write"]
timestamp: 2026-12-19T12:07:12.564611+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 6
confidence: 1
---
# Summary

A PopClip action JavaScript file was written to integrate with the Hermes service. It captures text from selection or clipboard, validates settings, sends a POST request via axios, and handles ask-mode replies or shows success. The design keeps all reusable logic in lib/hermes-client.js for testability outside PopClip and ensures failures never overwrite user text.

## Facts
- Created a PopClip JavaScript action at /home/davec/.hermes/kan (path truncated)
- File is a thin entry point; reusable logic lives in lib/hermes-client.js
- Flow: capture selection or clipboard -> validate endpoint/API key -> POST to Hermes -> success feedback or actionable error without modifying text
- Uses axios (1.12.x) bundled by PopClip, requires network entitlement from Config.plist
- Supports ask mode with reply display options: bar, paste, copy, silent
- Uses Idempotency-Key per invocation to prevent duplicate turns on retry
- References contract INTEGRATION.md (task t_1d79f8ff) and implementation task t_910c8483
- Tool call completed successfully in 276ms, no error

## Concepts
- PopClip JavaScript action
- Hermes client integration
- Idempotency-Key
- ask mode reply handling

## Files
- `/home/davec/.hermes/kan`
- `lib/hermes-client.js`

_Importance: 6 · Confidence: 1_
