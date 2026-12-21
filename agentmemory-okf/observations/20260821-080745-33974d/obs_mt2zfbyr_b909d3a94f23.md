---
type: CommandRun
title: CLI quick_commands dispatch investigation
description: grep results from hermes_cli codebase showing dispatch paths
resource: agentmemory://observation/obs_mt2zfbyr_b909d3a94f23
tags: ["CLI command dispatch", "quick_commands", "slash-command dispatch", "hermes CLI", "commandrun"]
timestamp: 2026-08-21T13:25:32.112391+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep to understand how the Hermes CLI dispatches quick_commands. Results reveal that quick_commands is a config key with an empty dict default, slash-command dispatch is shared across CLI/gateway/TUI in loops.py, and dispatch observers are documented in plugins.py. main.py and bang_shell.py show additional dispatch fast paths and shell reuse of the quick_commands sanitizer.

## Facts
- plugins.py lines 368-371 document slash-command dispatch observer (#64204) and gateway canonical-command dispatch
- config.py line 5152 defines "quick_commands" config key; config_defaults.py line 2385 sets default to {}
- loops.py line 847 contains shared slash-command dispatch used by CLI, gateway, and TUI with same logic
- main.py line 3165 references cmd_chat dispatch via subcommand dispatch; line 4826 covers fast paths like --version and slash-command dispatch
- write_approval_commands.py line 51 handles subcommand dispatch; bang_shell.py lines 133,172 reuse quick_commands sanitizer with shell=True
- Command searched ~/.hermes/hermes-agent/hermes_cli/ for quick_command / QUICK_COMMAND / command.dispatch patterns in Python files

## Concepts
- CLI command dispatch
- quick_commands
- slash-command dispatch
- hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/loops.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/write_approval_commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
