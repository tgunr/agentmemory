---
type: Error
title: Tests fail: ModuleNotFoundError for hermes_state_runtime
description: tests/gateway/test_session_profile_move_authority.py — 2 failures
resource: agentmemory://observation/obs_mxhr9jzi_ed0b231c73df
tags: ["ModuleNotFoundError", "import path refactor", "hermes_state_runtime", "RuntimeStoreError", "error"]
timestamp: 2026-12-10T16:12:27.630844+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The test suite for session profile move authority fails at import time because the test references a module `hermes_state_runtime` that does not exist in the codebase. The test imports `RuntimeStoreError` from it. This may be a stale import left from a refactor, or the module was renamed/removed. Need to locate the correct module exposing `RuntimeStoreError` and update the import.

## Facts
- Both tests in tests/gateway/test_session_profile_move_authority.py failed
- Failure cause: from hermes_state_runtime import RuntimeStoreError raises ModuleNotFoundError: No module named 'hermes_state_runtime'
- Tests: test_moves_the_row_and_archives_the_source, test_refusals
- Also deprecation warning: hermes_state.SessionDB deprecated, removed in v0.27.0; use persistence_assembly.open_persistence
- Repo: /Users/davec/.hermes/hermes-agent

## Concepts
- ModuleNotFoundError
- import path refactor
- hermes_state_runtime
- RuntimeStoreError

## Files
- `tests/gateway/test_session_profile_move_authority.py`

_Importance: 6 · Confidence: 1_
