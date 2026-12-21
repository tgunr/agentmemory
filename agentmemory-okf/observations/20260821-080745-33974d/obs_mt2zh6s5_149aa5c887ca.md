---
type: CommandRun
title: grep for quick_command in hermes_cli Python files
description: Searched ~/.hermes/hermes-agent/hermes_cli/*.py for process_command and quick_command
resource: agentmemory://observation/obs_mt2zh6s5_149aa5c887ca
tags: ["grep command", "quick_commands configuration", "shell=True terminal execution", "commandrun"]
timestamp: 2026-08-21T13:26:58.706315+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

A terminal grep searched the Hermes CLI Python source for occurrences of "process_command" and "quick_command". Results show quick_commands is used as a config key with an empty dict default, referenced in config.py and config_defaults.py, and referenced in bang_shell.py regarding shell command sanitization and shell=True usage.

## Facts
- bang_shell.py line 133 references quick_commands sanitizer reuse with local terminal backend
- bang_shell.py line 172 has comment about shell=True being intentional matching quick_commands
- config_defaults.py line 2385 defines "quick_commands": {} as empty default
- config.py line 5152 references "quick_commands" as a config key
- Command exited with code 0 and no error output

## Concepts
- grep command
- quick_commands configuration
- shell=True terminal execution

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
