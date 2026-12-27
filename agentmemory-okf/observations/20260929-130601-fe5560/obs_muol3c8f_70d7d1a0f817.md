---
type: CommandRun
title: Ran Hermes TUI gateway test suite, one test failed
description: Post-patch validation on local Hermes agent checkout
resource: agentmemory://observation/obs_muol3c8f_70d7d1a0f817
tags: ["Python unit testing", "test runner", "Hermes agent", "gateway restart", "end-to-end testing", "commandrun"]
timestamp: 2026-09-30T20:54:56.172185+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Ran three TUI gateway test files after a code patch to verify the Hermes desktop integration. Two test files passed completely, while test_subagent_snapshot.py had one failure out of eight tests. The inline comment indicates the running gateway (pid 75669) needs a restart via launchctl to load the patched code, since Python already imported the old module.

## Facts
- Executed scripts/run_tests.sh in /Users/davec/.hermes/hermes-agent for three test files
- test_attach_does_not_wait_for_agent.py: 6 passed
- test_busy_compression_demotion.py: 9 passed
- test_subagent_snapshot.py: 7 passed, 1 failed
- Summary: 3 files, 22 tests passed, 1 failed, completed in 5.7s with 10 workers
- Command duration was 9.18s, exit code 0
- Comment notes gateway pid 75669 must restart to pick up code changes since Python already imported the module

## Concepts
- Python unit testing
- test runner
- Hermes agent
- gateway restart
- end-to-end testing

## Files
- `/Users/davec/.hermes/hermes-agent`
- `scripts/run_tests.sh`
- `tests/tui_gateway/test_attach_does_not_wait_for_agent.py`
- `tests/tui_gateway/test_busy_compression_demotion.py`
- `tests/tui_gateway/test_subagent_snapshot.py`

_Importance: 4 · Confidence: 1_
