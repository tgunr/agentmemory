---
type: CommandRun
title: Smoke test fails with ESM require error
description: Node.js smoke test executed via terminal
resource: agentmemory://observation/obs_mxudm0ng_d1b039d283f5
tags: ["ESM vs CommonJS module interop", "top-level await", "ERR_REQUIRE_ASYNC_MODULE", "smoke testing", "commandrun"]
timestamp: 2026-12-19T12:11:14.764200+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 6
confidence: 1
---
# Summary

A Node.js smoke test was run against a Hermes kanban workspace. The test suite failed because smoke-test.js uses require() to load hermes.js, which is an ESM module with top-level await. Node.js throws ERR_REQUIRE_ASYNC_MODULE, causing 16 test failures related to ask mode reply handling and conversation session key.

## Facts
- Command: cd /home/davec/.hermes/kanban/workspaces/t_910c8483 && node tools/smoke-test.js 2>&1 | tail -40
- Error: ERR_REQUIRE_ASYNC_MODULE - require() cannot be used on ESM graph with top-level await
- Root cause: smoke-test.js requires Hermes.popclipext/hermes.js which uses top-level await
- Test results: 15 checks passed, 16 failed
- Exit code: 0 despite test failures
- Failed tests include ask mode reply display, copy behavior, empty reply reporting, and X-Hermes-Session-Key header

## Concepts
- ESM vs CommonJS module interop
- top-level await
- ERR_REQUIRE_ASYNC_MODULE
- smoke testing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/hermes.js`

_Importance: 6 · Confidence: 1_
