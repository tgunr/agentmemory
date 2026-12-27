---
type: CommandRun
title: Git commit failed due to branch tracking policy
description: Attempted to commit quick command arg substitution fixes on main branch
resource: agentmemory://observation/obs_mu6yuscm_80fea7e34fde
tags: ["git commit branch tracking policy", "quick command arg substitution", "tui_gateway refactor", "hermes_cli", "commandrun"]
timestamp: 2026-09-18T13:00:20.609261+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

An attempt to commit quick command argument substitution fixes across cli.py, gateway dispatch, tui_gateway methods_tools, and tests was blocked because the local main branch tracks origin/main and the repository policy requires commits on a branch tracking tg/*. The command returned an error rather than creating a commit.

## Facts
- Tool: execute_code ran git add + git commit in ~/.hermes/hermes-agent
- Files staged: hermes_cli/quick_command_args.py, cli.py, gateway/run_inbound.py, tui_gateway/methods_tools.py, tests/hermes_cli/test_quick_command_args.py
- Commit message: Fix quick command arg substitution regression (restore $1/$@ in all dispatch paths)
- Error: Branch 'main' tracks 'origin/main'; commits on this branch will push to origin. Must switch to a branch tracking 'tg/*' or use 'git branch --set-upstream-to=tg/main'.
- Duration: 14.47 seconds, kernel reused/remote, execution count 37
- Context mentions restoring commit 5dd05917e8 behavior and re-applying substitute_quick_command_args via shared helper with shlex.split ValueError fallback

## Concepts
- git commit branch tracking policy
- quick command arg substitution
- tui_gateway refactor
- hermes_cli

## Files
- `hermes_cli/quick_command_args.py`
- `cli.py`
- `gateway/run_inbound.py`
- `tui_gateway/methods_tools.py`
- `tests/hermes_cli/test_quick_command_args.py`

_Importance: 5 · Confidence: 1_
