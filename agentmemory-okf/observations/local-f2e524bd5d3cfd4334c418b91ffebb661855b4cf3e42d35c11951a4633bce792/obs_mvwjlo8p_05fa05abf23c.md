---
type: CommandRun
title: Located session.workspace.move tests and implementation references
description: Recursive grep in ~/.hermes/hermes-agent limited to the first 10 Python matches
resource: agentmemory://observation/obs_mvwjlo8p_05fa05abf23c
tags: ["session.workspace.move", "TUI gateway", "Python method dispatch", "profile scope", "workspace move", "remote project directory", "commandrun"]
timestamp: 2026-10-31T15:15:04.053871+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

A recursive grep for the TUI gateway method session.workspace.move returned ten matches, mostly tests in the main repository and one worktree. It located method invocation and parametrization plus the worktree registration and decorator, providing locations to inspect for workspace move and profile scope behavior.

## Facts
- Command ran cd ~/.hermes/hermes-agent and grep -rn "session.workspace.move" --include=*.py . | head -10; exit code was 0.
- tests/tui_gateway/test_tui_gateway_server.py:22222 calls server._methods['session.workspace.move'] directly.
- tests/tui_gateway/test_tui_gateway_server.py:22282 contains a docstring stating session.workspace.move must not reject a remote project dir that does not..., and line 22300 assigns resp from the same method.
- tests/tui_gateway/test_legacy_fallback_profile_scope.py:3 mentions session.most_recent, session.workspace.move, and session.foreign.* opening _profile_db.
- tests/tui_gateway/test_session_profile_move.py:3 describes session.workspace.move as the profile-side twin tied to the desktop session menu.
- tests/tui_gateway/test_session_agent_cwd.py:127 parametrizes actions including project-tool, session.cwd.set, and session.workspace.move; line 189 calls runtime.move('session.workspace.move', session, runtime.new).
- In .kilo/worktrees/foil-mailman, tests/test_tui_gateway_server.py:19901 calls server._methods['session.workspace.move'], tui_gateway/server.py:328 registers the method name, and tui_gateway/methods_session.py:967 decorates it with @method('session.workspace.move').

## Concepts
- session.workspace.move
- TUI gateway
- Python method dispatch
- profile scope
- workspace move
- remote project directory

## Files
- `tests/tui_gateway/test_tui_gateway_server.py`
- `tests/tui_gateway/test_legacy_fallback_profile_scope.py`
- `tests/tui_gateway/test_session_profile_move.py`
- `tests/tui_gateway/test_session_agent_cwd.py`
- `.kilo/worktrees/foil-mailman/tests/test_tui_gateway_server.py`
- `.kilo/worktrees/foil-mailman/tui_gateway/server.py`
- `.kilo/worktrees/foil-mailman/tui_gateway/methods_session.py`

_Importance: 4 · Confidence: 1_
