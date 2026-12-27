---
type: CommandRun
title: 9 tests failed in test_projects_rpc.py due to real home I/O guard violation
description: Ran pytest on tests/tui_gateway/test_projects_rpc.py; 38 passed, 9 failed in 7.37s
resource: agentmemory://observation/obs_mxixtzp8_b07e9e3940af
tags: ["pytest test failure", "file I/O guard / home_io_guard", "HERMES_HOME isolated fixture", "git init subprocess guard", "authoritative scan cache replacement", "commandrun"]
timestamp: 2026-12-11T12:04:04.988878+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A test run on tests/tui_gateway/test_projects_rpc.py completed with 9 failures and 38 passes. The failures are caused by a live-system guard in tests/home_io_guard.py that blocks real file I/O against /Users/davec/.hermes/manifest.json; a test helper invoking git init triggers the guard through gateway status checks in gateway/status.py. This indicates tests are writing to or inspecting the real Hermes home instead of isolated fixtures.

## Facts
- Tool: terminal; command ran for 26368ms with status ok and no error message
- Collected 47 tests; 38 passed, 9 failed in tests/tui_gateway/test_projects_rpc.py
- Failed tests include test_remote_scan_full_authoritative_replaces_cache and 8 related remote scan/cache tests
- AssertionError: TEST BUG: file I/O against the REAL hermes home: /Users/davec/.hermes/manifest.json (tests/home_io_guard.py:160)
- Failure triggered by git init in test helper _git_repo, checked by tests/_fixtures/live_system_guard.py via gateway_spawn_intent_subcommand
- Environment: platform darwin, Python 3.14.9, pytest 9.1.1, rootdir /Users/davec/.hermes/hermes-agent

## Concepts
- pytest test failure
- file I/O guard / home_io_guard
- HERMES_HOME isolated fixture
- git init subprocess guard
- authoritative scan cache replacement

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `tests/home_io_guard.py`
- `tests/_fixtures/live_system_guard.py`
- `gateway/status.py`

_Importance: 5 · Confidence: 1_
