---
type: CommandRun
title: Located shell command definition in CLI commands
description: Searched hermes_cli/commands.py for references to "shell"
resource: agentmemory://observation/obs_ms681nsj_ab0ed1129602
tags: ["shell command", "CLI commands", "ripgrep", "Python command definitions", "commandrun"]
timestamp: 2026-07-29T15:10:26.992065+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

A terminal search was run from ~/.hermes/hermes-agent to find where the shell command is defined. The result identified the shell CLI command definition at line 247, showing it executes a shell command directly and is CLI-only.

## Facts
- ripgrep search found one matching line at line 247 in hermes_cli/commands.py.
- The match is CommandDef("shell", "Execute a shell command directly (CLI only)", ...).
- The command exited with code 0 and no error output.

## Concepts
- shell command
- CLI commands
- ripgrep
- Python command definitions

## Files
- `~/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 2 · Confidence: 1_
