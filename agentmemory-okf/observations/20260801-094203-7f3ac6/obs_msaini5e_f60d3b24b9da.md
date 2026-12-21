---
type: Search
title: Session CWD follow test file searched
description: Searched test_session_cwd_follow.py for test/session_cwd/terminal/cwd patterns
resource: agentmemory://observation/obs_msaini5e_f60d3b24b9da
tags: ["pytest fixtures", "git worktree", "session CWD tracking", "terminal tool integration", "TUI gateway server", "monkeypatching / test mocking", "search"]
timestamp: 2026-08-01T15:18:26.972529+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

A file search was run on the session CWD follow test file to locate test definitions and terminal/session_cwd references. The output shows pytest fixtures that set up a real git repo with a linked worktree, monkeypatch server database/persistence functions, and tests that verify session CWD reconciliation behavior from the terminal. Results were truncated at line 78.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_session_cwd_follow.py
- Pattern used: def test_|session_cwd|terminal|cwd
- Total match count: 110, results truncated
- Fixtures defined: repo_with_worktree, session, _no_db (autouse)
- _no_db monkeypatches server._get_db, _persist_session_git_meta, _register_session_cwd, _is_local_terminal_backend
- Tests reference terminal_tool.record_session_cwd and terminal_tool.clear_session_cwd
- test_settling_in_a_worktree_reanchors_the_session asserts server._reconcile_session_cwd_from_terminal returns True
- test_a_subdirectory_of_the_same_checkout_is_not_a_move was partially shown

## Concepts
- pytest fixtures
- git worktree
- session CWD tracking
- terminal tool integration
- TUI gateway server
- monkeypatching / test mocking

## Files
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_session_cwd_follow.py`

_Importance: 5 · Confidence: 1_
