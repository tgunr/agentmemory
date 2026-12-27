---
type: CommandRun
title: Grep originalLoad in smoke-test.js
description: Inspected axios module replacement logic in the smoke test
resource: agentmemory://observation/obs_mxudroxi_cfccbdb5f03d
tags: ["Node.js module mocking", "require cache invalidation", "axios transport replacement", "commandrun"]
timestamp: 2026-12-19T12:15:39.510378+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The grep output shows how the smoke test replaces the bundled axios module for one run by overriding Node's Module._load and clearing the library require cache. This is relevant when debugging module mocking or test isolation in the PopClip JavaScript action.

## Facts
- Command searched for "const originalLoad" in /home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js
- Lines 117-121 monkeypatch Module._load to return a transport object when request is "axios"
- Line 122 deletes the cached LIB module before requiring it again

## Concepts
- Node.js module mocking
- require cache invalidation
- axios transport replacement

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 4 · Confidence: 1_
