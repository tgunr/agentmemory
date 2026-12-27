---
type: file_edit
title: Updated smoke test to run PopClip entry asynchronously
description: Patch to tools/smoke-test.js changes how the entry point is executed
resource: agentmemory://observation/obs_mxudouqs_b2efc0cf786d
tags: ["Node.js module mocking", "PopClip JavaScript action", "top-level await", "smoke test harness", "require cache", "async IIFE", "file_edit"]
timestamp: 2026-12-19T12:13:27.076101+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

The smoke test harness was patched to execute the PopClip entry by reading its source and wrapping it in an async function instead of requiring it and waiting a tick. This supports top-level await in the entry and ensures the run settles before assertions while retaining the axios module interception.

## Facts
- Patch to /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js succeeded and lint status was ok.
- Removed deletion of ENTRY from require.cache and replaced require(ENTRY) with a setTimeout(0) settle wait.
- Execution now reads ENTRY with fs.readFileSync and runs it through new Function wrapped in an async IIFE to support top-level await.
- The change awaits the wrapped entry so the run settles before assertions, and restores Module._load in the finally block.
- Module._load interception still returns the bundled transport when request is axios and otherwise delegates to originalLoad.

## Concepts
- Node.js module mocking
- PopClip JavaScript action
- top-level await
- smoke test harness
- require cache
- async IIFE

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 5 · Confidence: 1_
