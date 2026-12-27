---
type: Search
title: Search for quick_command and slash_exec patterns in Hermes CLI
description: Searched /Users/davec/.hermes/hermes-agent/hermes_cli for quick_command|quickcommand|def run_quick|slash_exec|exec.*quick
resource: agentmemory://observation/obs_mtfaje17_870eef15d770
tags: ["quick commands", "slash_exec", "Hermes CLI", "search"]
timestamp: 2026-08-30T04:09:51.305209+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A file search across the Hermes CLI codebase found 74 matches for quick command and slash_exec patterns. The results reveal that quick_commands is a user-configurable exec-only command feature with empty defaults in config_defaults.py, a CLI entry point in backup.py, and integration with slash_exec's CommandContext/execute_command in cli_commands_mixin.py and bang_shell.py.

## Facts
- Search returned 74 total matches; output was truncated
- backup.py line 2064 defines run_quick_backup(args) as CLI entry point for hermes backup --quick
- config.py line 5329 lists "quick_commands" as a configuration key
- config_defaults.py line 2542 sets default "quick_commands": {}; comment states user-defined quick commands bypass the agent loop and are exec only type
- cli_commands_mixin.py imports CommandContext and execute_command from hermes_cli.slash_exec
- bang_shell.py references quick_commands as the sanitizer used to filter Hermes-managed secrets from bang command environments

## Concepts
- quick commands
- slash_exec
- Hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/backup.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
