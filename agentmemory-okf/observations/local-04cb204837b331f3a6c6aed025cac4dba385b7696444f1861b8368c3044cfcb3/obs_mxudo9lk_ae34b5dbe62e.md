---
type: Search
title: Inspected smoke-test.js axios stub and require-cache logic
description: Grep for "Replace the bundled" in tools/smoke-test.js within workspace t_910c8483
resource: agentmemory://observation/obs_mxudo9lk_ae34b5dbe62e
tags: ["Node.js Module._load interception", "require cache invalidation", "smoke test harness", "axios mocking/stubbing", "search"]
timestamp: 2026-12-19T12:12:59.672870+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 2
confidence: 1
---
# Summary

The agent inspected the smoke test harness to understand how it intercepts the bundled axios module and captures output from running the entry point. This reveals the test's mocking and result-collection mechanism, which matters when reasoning about what the smoke test asserts or how to modify it without breaking stubs.

## Facts
- grep matched line 115 of tools/smoke-test.js: "// Replace the bundled \"axios\" module for this run."
- Test harness overrides Node's Module._load so that any request for "axios" returns a custom `transport` object, delegating all other requests to the original loader.
- Before requiring the entry, it deletes require.cache entries for ENTRY and LIB to force re-evaluation, then requires ENTRY inside try/catch.
- Because the entry point ends with `await main()`, the test waits one setTimeout(0) tick for it to settle and captures shown, printed, pasted, copied, success, error, and axiosCalls (transport.calls).
- Module._load is restored to originalLoad in a finally block regardless of outcome.

## Concepts
- Node.js Module._load interception
- require cache invalidation
- smoke test harness
- axios mocking/stubbing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 2 · Confidence: 1_
