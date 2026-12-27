---
type: Search
title: Located quick_commands dispatch in cli.py and hermes_cli modules
description: Grep for QUICK_COMMAND/quick_command/process_command/exec_cmd across /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4bj5lh_f85969f781f9
tags: ["quick_commands", "process_command", "CLI slash command dispatch", "subprocess shell=True", "Hermes agent CLI", "search"]
timestamp: 2026-08-22T11:52:12.049994+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

A grep across the Hermes agent codebase mapped how the quick_commands configuration is exposed, resolved, and executed. The key finding is that slash-style quick commands are stored in config, interpolated, and run through a shell subprocess with shell=True deliberately enabled, with dispatch looping back through process_command for aliases. This matters for understanding command execution semantics and any security implications of user-defined shell commands.

## Facts
- cli.py:11771 defines process_command(self, command: str) -> bool, the central slash-command dispatcher.
- cli.py:12331-12381 resolves quick commands: base_cmd.lstrip("/") is looked up in self.config.get("quick_commands", {}), exec_cmd = qcmd.get("command", "") with placeholder substitutions, executed via subprocess with shell=True and capture_output=True (comment notes shell=True is intentional because quick_commands are user-defined), then dispatch recurses via process_command(aliased_command).
- cli.py:9381-9384 prints a "Quick Commands" menu when quick_commands is configured and no query was supplied.
- hermes_cli/config_defaults.py:2395 defines the default "quick_commands": {}.
- hermes_cli/config.py:5152 lists quick_commands among configuration keys.
- hermes_cli/main.py:1725-1735 builds exec_cmd and calls os.execvp(exec_cmd[0], exec_cmd) for process replacement.
- hermes_cli/bang_shell.py:172 notes shell=True is intentional and matches quick_commands; line 133 reuses the same sanitizer and local terminal backend.
- hermes_cli/cli_commands_mixin.py:1199 notes sessions fall through process_command's elif chain; comments at 3236 and cli.py 5503/12707/12878-12881/17838-17877 describe how process_command returns to interactive loops and queue slots.
- hermes_cli/plugins.py:371 notes the gateway has a canonical-command dispatch separate from cli.py process_command.

## Concepts
- quick_commands
- process_command
- CLI slash command dispatch
- subprocess shell=True
- Hermes agent CLI

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins.py`

_Importance: 6 · Confidence: 1_
