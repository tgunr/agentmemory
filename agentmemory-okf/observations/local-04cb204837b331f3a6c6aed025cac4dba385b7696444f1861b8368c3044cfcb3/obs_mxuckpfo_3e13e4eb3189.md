---
type: FileRead
title: Read Hermes PopClip smoke-test.js
description: Offline Node.js test stubbing PopClip globals for hermes.js entry point
resource: agentmemory://observation/obs_mxuckpfo_3e13e4eb3189
tags: ["smoke testing", "stubbed globals", "PopClip extension", "endpoint validation", "clipboard fallback", "fileread"]
timestamp: 2026-12-19T11:42:13.956416+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

Read the smoke-test.js file which exercises the real Hermes PopClip extension entry point (hermes.js) in Node without macOS or PopClip by stubbing globals. The test suite validates option reading, input resolution (selection vs clipboard fallback), endpoint normalization, and error handling for missing input or API key.

## Facts
- File path: /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js
- Tool: read_file, status: ok, duration: 48ms, no error
- Tests stub global.pasteboard, global.popclip (input, options, showText, settingsRequiredError), and global.print
- ENTRY resolved to ../Hermes.popclipext/hermes.js relative to test file
- Test cases cover: selection sent to /v1/runs, clipboard fallback, fallback-disabled error, empty-input error, missing API key settings error
- Token leakage guard asserted: printed output must not include test-key
- Endpoint normalization tested (trailing slash removed)

## Concepts
- smoke testing
- stubbed globals
- PopClip extension
- endpoint validation
- clipboard fallback

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 3 · Confidence: 1_
