---
type: file_edit
title: Pass globals into smoke-test Function wrapper
description: tools/smoke-test.js — PopClip action execution shim
resource: agentmemory://observation/obs_mxudqbdh_6c9fa179a23a
tags: ["PopClip JavaScript action", "Function constructor scoping", "async wrapper", "smoke test harness", "file_edit"]
timestamp: 2026-12-19T12:14:35.285254+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke-test harness wraps the PopClip JavaScript action source in an async Function to emulate PopClip's execution model. It was edited to pass require, print, popclip, and pasteboard into that Function scope, since they are not automatically globals inside a Function body. This ensures top-level await and assertions in the action run with the same environment PopClip provides.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js
- new Function now declares "require", "print", "popclip", "pasteboard" as formal parameters
- wrapped() is now invoked with require, global.print, global.popclip, global.pasteboard
- Reason: these identifiers are not globals inside a Function scope, so the action code could not resolve them previously
- Patch applied successfully; lint ok

## Concepts
- PopClip JavaScript action
- Function constructor scoping
- async wrapper
- smoke test harness

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
