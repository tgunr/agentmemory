---
type: CommandRun
title: pytest execution failed with ImportError
description: Running specific tests in a git worktree
resource: agentmemory://observation/obs_mwgxxlgy_8451d9131f61
tags: ["ImportError", "pydantic", "pydantic_core", "pytest collection error", "git worktree", "commandrun"]
timestamp: 2026-11-14T21:51:38.479789+00:00
source: agentmemory
session_id: local-c79a1792a581ab52288ff7977f9a6791a4872a595f133ed8252418add438aa0e
importance: 5
confidence: 1
---
# Summary

The agent attempted to run a subset of RPC tests in a temporary worktree environment. The tests failed immediately during collection due to a broken pydantic_core installation or an incompatible version mismatch between pydantic and pydantic_core.

## Facts
- The command attempted to run pytest on tests/tui_gateway/test_projects_rpc.py using a git worktree at /tmp/hermes-upstream
- The execution failed during test collection
- Error: ImportError: cannot import name 'ArgsKwargs' from 'pydantic_core._pydantic_core' (unknown location)
- The failure occurs within the pydantic and pydantic_core libraries

## Concepts
- ImportError
- pydantic
- pydantic_core
- pytest collection error
- git worktree

## Files
- `/tmp/hermes-upstream/tests/tui_gateway/test_projects_rpc.py`

_Importance: 5 · Confidence: 1_
