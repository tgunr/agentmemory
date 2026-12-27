---
type: discovery
title: Unresolved git merge conflict in _dispatch_quick
description: tui_gateway/methods_tools.py lines 488-498
resource: agentmemory://observation/obs_mxiwld9d_064662d95e52
tags: ["merge conflict resolution", "quick_commands", "arg substitution $1/$@", "discovery"]
timestamp: 2026-12-11T11:29:23.041912+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 8
confidence: 1
---
# Summary

A read of methods_tools.py revealed an unresolved git merge conflict in _dispatch_quick's exec branch. HEAD keeps the old terminal_backends import and direct command execution, while the incoming commit both migrates to tools.environments.local and adds argument substitution via hermes_cli.quick_commands.substitute_quick_command_args. The conflict must be resolved before editing nearby code; the intended resolution likely combines the new module path with the arg substitution.

## Facts
- File /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py contains 1 unresolved merge-conflict block in function _dispatch_quick
- HEAD side uses terminal_backends.local.build_subprocess_env() and runs qc command directly without arg substitution
- Incoming side (59cfc4bc59) uses tools.environments.local.build_subprocess_env() and calls hermes_cli.quick_commands.substitute_quick_command_args(qc command, arg) before running
- Conflict located at lines 490-497, within the exec-type quick command branch
- The incoming commit fixes quick_commands to substitute $1/$@ args in slash command dispatch

## Concepts
- merge conflict resolution
- quick_commands
- arg substitution $1/$@

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 8 · Confidence: 1_
