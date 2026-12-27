---
type: CommandRun
title: Searched hermes_cli for command dispatch and quick command patterns
description: Post-tool-call code execution searching Python files in the Hermes CLI package
resource: agentmemory://observation/obs_mumzt8gi_d348a2da6fa7
tags: ["command dispatch", "quick commands", "hermes_cli", "commandrun"]
timestamp: 2026-09-29T18:11:26.605680+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

An agent searched the Hermes CLI Python source tree to understand how commands are dispatched and how quick commands are configured. The search found resolve_command in commands.py and quick_commands references in cli_info_mixin.py, bang_shell.py, config.py, and config_defaults.py, mapping out the command resolution and shell command infrastructure.

## Facts
- Tool: execute_code via hermes_tools.search_files in /Users/davec/.hermes/hermes-agent/hermes_cli
- First search for exec/shell directive patterns returned 0 matches
- Second search for dispatch_command|resolve_command|quick_command found 9 matches across 5 files
- commands.py line 355 defines resolve_command(name: str) -> CommandDef | None
- cli_info_mixin.py lines 346-349 iterate quick_commands for display
- bang_shell.py lines 93 and 115 reference quick_commands sanitizer and shell=True usage
- config.py line 3114 lists quick_commands among config keys
- config_defaults.py line 1682 sets default "quick_commands": {}

## Concepts
- command dispatch
- quick commands
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 5 · Confidence: 1_
