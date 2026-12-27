---
type: CommandRun
title: Investigated existing shell-escape and bang-command patterns in Hermes CLI
description: Searched commands.py and cli.py for "!", shell_exec, and !-prefix handling
resource: agentmemory://observation/obs_muf7hh1q_ac6ceb8d2d7c
tags: ["shell escape", "bang command", "!-prefix handling", "CLI command registry", "commandrun"]
timestamp: 2026-09-24T07:24:05.384924+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Ran grep searches to determine whether the Hermes CLI already supports shell-escape or "!"-prefixed commands. Found no dedicated shell/exec command in the registry, but confirmed !-prefix handling exists in cli_tui_mixin.py and bang_shell.py, suggesting shell command execution is partially implemented.

## Facts
- No existing "!" command definitions, shell_escape, or bang_command found in hermes_cli/commands.py
- CommandDef registry search for shell/exec/term returned unrelated matches: "redraw" (line 62) and "plan" (line 132)
- '!'-prefix dispatch exists in hermes_cli/cli_tui_mixin.py line 1527 via _is_local_dispatch checking text.strip().startswith("!")
- '!'-prefix detection exists in hermes_cli/bang_shell.py line 29 via startswith("!") check

## Concepts
- shell escape
- bang command
- !-prefix handling
- CLI command registry

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
