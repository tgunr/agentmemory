---
type: Search
title: Located _substitute_quick_command_args definition and call site
description: Searched hermes-agent codebase and git history for quick command arg substitution helper
resource: agentmemory://observation/obs_mu6w5iv1_8c1f23e0ccf6
tags: ["quick command argument substitution", "slash command dispatch", "git history investigation", "search"]
timestamp: 2026-09-18T11:44:42.682754+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

Searched the hermes-agent codebase for the helper `_substitute_quick_command_args` to find where it is defined and used. It lives in tui_gateway/methods_tools.py (definition line 14, call site line 475). Git history confirms it was introduced in commits focused on substituting $1/$@ arguments in slash command dispatch, which is relevant to understanding how quick command arguments are processed before execution.

## Facts
- Function `_substitute_quick_command_args(cmd: str, arg: str) -> str` is defined at line 14 in tui_gateway/methods_tools.py
- It is called at line 475 in the same file with argument ' 0
- Full path: /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py
- Git commits 5dd05917e8 and 8630981230 both add "fix(quick_commands): substitute $1/$@ args in slash command dispatch"
- Commit 99942cf91b is "feat: sidebar profile/connection switching + statusbar items + TUI tools"

## Concepts
- quick command argument substitution
- slash command dispatch
- git history investigation

## Files
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
