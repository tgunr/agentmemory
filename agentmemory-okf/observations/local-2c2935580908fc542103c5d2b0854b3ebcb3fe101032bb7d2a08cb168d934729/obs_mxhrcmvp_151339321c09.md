---
type: CommandRun
title: Session profile move authority tests pass
description: Ran pytest on two test files with 7 tests passing
resource: agentmemory://observation/obs_mxhrcmvp_151339321c09
tags: ["pytest", "test execution", "session profile move authority", "commandrun"]
timestamp: 2026-12-10T16:14:51.349980+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

Ran two pytest test files for session profile move authority in the hermes-agent repository. All 7 tests across 2 files passed with 100% completion in 5.1 seconds using 10 workers, confirming the move authority functionality works correctly.

## Facts
- Executed: cd ~/.hermes/hermes-agent && scripts/run_tests.sh tests/gateway/test_session_profile_move_authority.py tests/tui_gateway/test_session_profile_move.py -q 2&>1 | grep -E "Summary|FAILED|passed|failed" | head -20
- Result: 2 files, 7 tests passed, 0 failed (100% complete) in 5.1s (10 workers)
- Exit code: 0, status: ok, duration: 11235 ms

## Concepts
- pytest
- test execution
- session profile move authority

## Files
- `~/.hermes/hermes-agent/scripts/run_tests.sh`
- `tests/gateway/test_session_profile_move_authority.py`
- `tests/tui_gateway/test_session_profile_move.py`

_Importance: 5 · Confidence: 1_
