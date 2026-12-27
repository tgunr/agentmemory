---
type: FileRead
title: Read methods_tools.py RPC handlers (lines 455-531)
description: TUI gateway CLI exec, command resolution, quick commands, plugins, session home scope
resource: agentmemory://observation/obs_mu72js6a_2be3e5d7a5b2
tags: ["RPC method handlers", "CLI command execution", "command resolution", "quick commands", "plugin commands", "session-scoped environment variables", "Python", "fileread"]
timestamp: 2026-09-18T14:43:45.631231+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The agent read a section of methods_tools.py containing RPC method definitions for the Hermes TUI gateway. The code exposes cli.exec for non-interactive CLI execution with credential inheritance, command.resolve for command metadata lookup, quick command dispatch with exec/alias stages, plugin command handling, and a session-scoped HERMES_HOME context manager. This reveals the command execution and resolution layer bridging the TUI and Hermes CLI.

## Facts
- cli.exec method runs `python -m hermes_cli.main` with argv; validates argv is list[str] (error 4003), checks _cli_exec_blocked, captures output capped at 48_000 chars, timeout max 600s, uses hermes_subprocess_env(inherit_credentials=True), error codes 5016/5017
- command.resolve RPC (code 5012) resolves command canonical name, description, category via hermes_cli.commands.resolve_command; returns error 4011 for unknown command
- _dispatch_quick handles quick_commands config: exec type runs subprocess.run with shell=True and build_subprocess_env(), redacts sensitive output, truncates at 4000 chars, error 4018; alias type returns target
- _plugin_command_handler retrieves handlers from hermes_cli.plugins; _run_plugin_command resolves plugin command results
- _session_home_scope context manager binds HERMES_HOME to session.profile_home; comment references issue #110695 about launch profile scoping
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- REDACTED_SECRET placeholder appears at line 527 within _session_home_scope

## Concepts
- RPC method handlers
- CLI command execution
- command resolution
- quick commands
- plugin commands
- session-scoped environment variables
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
