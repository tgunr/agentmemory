---
type: CommandRun
title: R Hermes agent test suite executed via scripts/run_tests.sh
description: Stashed local changes, ran 3 test files, then restored via git stash pop
resource: agentmemory://observation/obs_muol0rnf_8d62cad15a78
tags: ["pytest test execution", "git stash/pop workflow", "test failure analysis", "commandrun"]
timestamp: 2026-09-30T20:52:56.183631+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a targeted test suite in the Hermes agent repository after stashing uncommitted changes. 21 of 33 tests failed across three files, concentrated in test_bang_shell_mode.py (15 failures) and test_readiness_singleflight.py (5 failures). Local changes were restored with git stash pop after completion.

## Facts
- Working tree stashed at commit 15ad5abfd9 (feat(desktop): add session-context store for gateway/profile/project)
- tests/tui_gateway/test_readiness_singleflight.py: 0 passed, 5 failed, 2.8s
- tests/tui_gateway/test_queued_prompt_restart_retire.py: 2 passed, 1 failed, 3.4s
- tests/hermes_cli/test_bang_shell_mode.py: 31 passed, 15 failed, 4.1s
- Summary: 3 files, 33 tests passed, 21 failed, 3 skipped, 100% complete, 4.1s, 10 workers
- git stash pop restored refs/stash@{0} (4efdfd42e2042da4d72ebe51657ed84335d45f27)
- Pre-test checks passed: test environment, agent-browser, cua-driver, tools + dependencies installed

## Concepts
- pytest test execution
- git stash/pop workflow
- test failure analysis

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/tui_gateway/test_readiness_singleflight.py`
- `tests/tui_gateway/test_queued_prompt_restart_retire.py`
- `tests/hermes_cli/test_bang_shell_mode.py`

_Importance: 5 · Confidence: 1_
