---
type: Search
title: grep for originalLoad in smoke-test.js
description: Located Module._load override reference
resource: agentmemory://observation/obs_mxudt3mz_a532ce36b892
tags: ["Module._load monkey-patch", "require hook", "smoke test", "search"]
timestamp: 2026-12-19T12:16:45.227718+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 0.9
---
# Summary

A grep search for "originalLoad" in tools/smoke-test.js found a single match at line 119, where Module._load is captured into originalLoad. This is part of a require-hook monkey-patching pattern in the smoke test.

## Facts
- File: tools/smoke-test.js in workspace t_910c8483
- Line 119: const originalLoad = Module._load;

## Concepts
- Module._load monkey-patch
- require hook
- smoke test

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 3 · Confidence: 0.9_
