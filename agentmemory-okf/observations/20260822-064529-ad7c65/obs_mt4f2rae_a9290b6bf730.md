---
type: CommandRun
title: Read process_command method in cli.py
description: Inspected slash command dispatch logic at lines 11771-11790
resource: agentmemory://observation/obs_mt4f2rae_a9290b6bf730
tags: ["slash command processing", "CLI dispatch", "command alias registry", "procesamiento de comandos slash", "commandrun"]
timestamp: 2026-08-22T13:31:25.475436+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read the process_command method from cli.py which handles slash command dispatch. The method lowercases commands only for dispatch matching while preserving original case for arguments, and resolves aliases through a central registry in hermes_cli/commands.py to keep alias additions localized.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py
- Lines read: 11771-11790
- Method: process_command(self, command: str) -> bool
- Command dispatch lowercases input for matching but preserves original case for arguments
- Alias resolution uses resolve_command from hermes_cli.commands module
- Adding a new alias requires only a one-line change in hermes_cli/commands.py

## Concepts
- slash command processing
- CLI dispatch
- command alias registry
- procesamiento de comandos slash

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
