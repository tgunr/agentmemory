---
type: discovery
title: Git merge conflict detected in quick_commands dispatch
description: Cherry-pick of 59cfc4bc59 conflicts with HEAD in tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mxiwl4fd_c690cbed21e4
tags: ["git merge conflict", "cherry-pick", "quick_commands dispatch", "discovery"]
timestamp: 2026-12-11T11:29:11.593883+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

A terminal command inspected git commit 59cfc4bc59 in ~/.hermes/hermes-agent to assess a cherry-pick. It confirmed upstream/main lacks quick_commands.py and discovered a merge conflict in tui_gateway/methods_tools.py's _dispatch_quick function between HEAD and the pick commit regarding command argument substitution and environment module selection.

## Facts
- Commit 59cfc4bc59 "fix(quick_commands): substitute $1/$@ args in slash command dispatch" touches 6 files with 82 insertions, 3 deletions
- Files changed: cli.py, gateway/run_inbound_hooks.py, hermes_cli/quick_commands.py, test_marked_home_quick_commands.py, tests/hermes_cli/test_quick_commands.py, tui_gateway/methods_tools.py
- upstream/main does not contain hermes_cli/quick_commands.py
- Three-way merge conflict in tui_gateway/methods_tools.py _dispatch_quick function around line 487
- HEAD version runs qc.get("command", "") directly using tools.environments.local.build_subprocess_env(); pick version substitutes args via hermes_cli.quick_commands.substitute_quick_command_args using terminal_backends.local.build_subprocess_env()

## Concepts
- git merge conflict
- cherry-pick
- quick_commands dispatch

## Files
- `tui_gateway/methods_tools.py`
- `hermes_cli/quick_commands.py`

_Importance: 6 · Confidence: 1_
