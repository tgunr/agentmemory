---
type: CommandRun
title: Fork slash command alias located in hermes_cli
description: execute_code ran grep to locate slash-command references and fork definition
resource: agentmemory://observation/obs_munxdac7_f3682c110fe3
tags: ["CLI slash commands", "fork alias", "hermes_cli", "command aliasing", "commandrun"]
timestamp: 2026-09-30T09:50:49.492676+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

An execute_code call searched the hermes-agent CLI for slash-command definitions, specifically fork/branch handling. The grep confirmed that "fork" is registered as an alias of the "Session" command in commands.py at line 77, supporting slash-command invocation with --here and name arguments. This helps map how fork-related TUI commands are wired into the CLI.

## Facts
- Searched hermes_cli Python files for "slash" references; 11 files matched, including commands.py and cli_tui_mixin.py
- commands.py line 77 defines "Session" command with aliases=("fork",) and args_hint="[--here] [name]"
- fork is an alias for the Session slash command, accepting an optional [--here] flag and [name] argument
- No output came from cli_tui_mixin.py for the fork-specific grep; only commands.py contained the fork alias

## Concepts
- CLI slash commands
- fork alias
- hermes_cli
- command aliasing

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_mixin.py`

_Importance: 4 · Confidence: 1_
