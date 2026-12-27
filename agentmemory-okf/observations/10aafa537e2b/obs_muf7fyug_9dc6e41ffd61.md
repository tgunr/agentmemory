---
type: CommandRun
title: cli.py regression fix: quick command arg substitution restored
description: Ran grep and git diff in /Users/davec/.hermes/hermes-agent to verify shell handling and inspect cli.py changes
resource: agentmemory://observation/obs_muf7fyug_9dc6e41ffd61
tags: ["quick command argument substitution", "shell command execution", "regression fix", "git diff review", "commandrun"]
timestamp: 2026-09-24T07:22:55.138620+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The agent checked whether /shell handling exists in cli.py and commands.py (neither found it via grep) and inspected the current git diff of cli.py. The diff reveals a 4-line regression fix that restores $1/$@ user argument substitution into exec_cmd before shell execution, imported from hermes_cli.quick_command_args, addressing a 2026-09-18 upstream refactor that dropped the substitution.

## Facts
- grep for shell patterns (canonical ==, /shell, _handle_shell) in cli.py returned no matches
- grep for CommandDef("shell") in hermes_cli/commands.py returned no matches
- git diff --stat cli.py shows 1 file changed, 4 insertions(+)
- git diff cli.py adds 4 lines around line 1221-1224 importing substitute_quick_command_args from hermes_cli.quick_command_args and applying it to exec_cmd before shell execution
- Comment notes this is a regression lock for a 2026-09-18 upstream refactor that silently dropped $1/$@ substitution

## Concepts
- quick command argument substitution
- shell command execution
- regression fix
- git diff review

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
