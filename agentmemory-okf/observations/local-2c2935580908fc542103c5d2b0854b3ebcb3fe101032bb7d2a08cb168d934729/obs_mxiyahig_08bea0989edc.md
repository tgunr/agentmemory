---
type: CommandRun
title: Test failures in test_projects_rpc.py on main branch
description: Ran pytest via scripts/run_tests.sh after git checkout main, then returned to projects/nesting branch
resource: agentmemory://observation/obs_mxiyahig_08bea0989edc
tags: ["pytest", "test execution", "git checkout branch switching", "false exit code from pipe", "commandrun"]
timestamp: 2026-12-11T12:16:54.568770+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command switched to the main branch, ran tests/tui_gateway/test_projects_rpc.py via scripts/run_tests.sh, then switched back to projects/nesting. The test suite reported 38 passed and 9 failed, marking the file as failed. Because the exit code comes from the pipe (tail/head) rather than the test runner, the run must be treated as failed until re-run without piping.

## Facts
- Command: cd ~/.hermes/hermes-agent && git checkout main && scripts/run_tests.sh tests/tui_gateway/test_projects_rpc.py; git checkout projects/nesting
- Test results: 38 passed, 9 failed; 1 of 1 file failed
- Test duration: 18.3s (summary 18.4s), total command duration 22829ms
- Modified file detected: hermes_cli/projects_db.py (shown as M in git checkout output)
- exit_code 0 is from tail/head pipe, not the test command; treat run as FAILED per hint

## Concepts
- pytest
- test execution
- git checkout branch switching
- false exit code from pipe

## Files
- `~/.hermes/hermes-agent/tests/tui_gateway/test_projects_rpc.py`
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
