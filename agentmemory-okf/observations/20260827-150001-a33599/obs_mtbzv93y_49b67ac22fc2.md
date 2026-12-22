---
type: discovery
title: Hermes slash command empty args root causes
description: Skill documentation for diagnosing empty args in Hermes quick_commands
resource: agentmemory://observation/obs_mtbzv93y_49b67ac22fc2
tags: ["Hermes slash commands", "quick_commands configuration", "shell argument dispatch", "profile-specific configuration", "asyncio subprocess execution", "shlex and shell quoting", "discovery"]
timestamp: 2026-08-27T20:47:50.487924+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 6
confidence: 1
---
# Summary

The tool returned a skill for diagnosing Hermes slash commands that execute without arguments. It identifies invalid quick_commands type slash and missing profile-specific quick_commands blocks as main causes, plus dispatch bugs across three code paths. This matters because patching only one dispatch path or profile leaves slash commands broken.

## Facts
- The skill hermes-slash-command-dispatch version 1.0.0 by Hermes Agent, licensed MIT, targets Hermes slash commands that run but receive empty args, with tags including hermes, slash-command, dispatch, quick_commands, exec, shlex, and shell-quoting.
- quick_commands type accepts only exec and alias; type: slash is invalid and causes unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py command.dispatch, with unsupported entries falling through and possibly yielding not a quick/plugin/bundle/skill command.
- Correct configuration uses type exec for shell commands or type alias for redirects to another slash command; args_hint and description are optional metadata.
- quick_commands are profile-specific in each profile config.yaml, so a command in the default profile may be missing in another profile such as develop; add the quick_command block to every profile that needs it and scripts can be shared via absolute ~/.hermes paths.
- Hermes has three dispatch paths for quick_commands type exec and all must be patched because the invocation route determines which path runs; patching only one leaves the others broken.
- In gateway/run.py, exec_cmd is passed verbatim to asyncio.create_subprocess_shell, so $1 and $@ expand to empty because no args are passed to the shell subprocess and the user prompt from event.get_command_args() is not injected; the fix must inject args before subprocess creation.
- Symptoms include errors like No prompt. Usage: optimize.py "your text" when argv is empty, literal quote characters in arguments, or terminal success versus slash-handler failure.

## Concepts
- Hermes slash commands
- quick_commands configuration
- shell argument dispatch
- profile-specific configuration
- asyncio subprocess execution
- shlex and shell quoting

## Files
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 6 · Confidence: 1_
