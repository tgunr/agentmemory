---
type: CommandRun
title: Test suite run reveals 9 failures in test_projects_rpc.py
description: pytest executed via scripts/run_tests.sh in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxixsonu_636ab413370c
tags: ["pytest", "test failure", "remote scan cache", "session activity tracking", "cache merging", "integration testing", "commandrun"]
timestamp: 2026-12-11T12:03:04.026308+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A batch of project and session-related tests ran in the hermes-agent repository. Seven of eight test files passed cleanly, but tests/tui_gateway/test_projects_rpc.py failed 9 of 38 tests, all centered on remote scan caching, cache merging versus replacement, policy precedence, and session activity handling. The process returned exit code 0 despite the failures because the output was filtered through grep for FAILED/✗ patterns.

## Facts
- 8 test files executed, 64 test cases total using 10 workers over 30.1s
- 67 passed, 9 failed; exactly 1 of 8 files failed
- All 9 failures are in tests/tui_gateway/test_projects_rpc.py (38 passed, 9 failed)
- Failure themes: remote scan cache merge/replace behavior, policy overwrite precedence, tilde expansion, cache clearing on unreadable/missing roots, session activity tracking
- Process exited with code 0 because the shell pipeline grep matched FAILED/✗ markers
- Command ran from ~/.hermes/hermes-agent via scripts/run_tests.sh with -q flag
- Tool duration was 23526ms; process_manage wait action with 180s timeout

## Concepts
- pytest
- test failure
- remote scan cache
- session activity tracking
- cache merging
- integration testing

## Files
- `tests/tui_gateway/test_projects_rpc.py`
- `scripts/run_tests.sh`

_Importance: 5 · Confidence: 1_
