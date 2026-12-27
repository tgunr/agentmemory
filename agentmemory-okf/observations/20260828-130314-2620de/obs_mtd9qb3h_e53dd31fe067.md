---
type: CommandRun
title: Quick command $1/$@ placeholder substitution located
description: Search for quick_commands, $1, $@, get_command_args in hermes-agent
resource: agentmemory://observation/obs_mtd9qb3h_e53dd31fe067
tags: ["quick_commands", "shell argument substitution", "$1 $@ placeholders", "Hermes agent", "get_command_args", "commandrun"]
timestamp: 2026-08-28T18:11:42.122014+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

A ripgrep search located the quick_commands feature implementation across the Hermes agent codebase. The core placeholder substitution logic lives in tui_gateway/methods_tools.py, where $1 is replaced with the whole argument as a single shell-quoted argument and $@ with each word as its own argument, supporting quoted and bare forms. gateway/run.py mirrors this pattern, reading quick_commands from config and substituting user args obtained via event.get_command_args().

## Facts
- Command ran in ~/.hermes/hermes-agent searching gateway/run.py, cli.py, tui_gateway/methods_tools.py
- tui_gateway/methods_tools.py lines 15-33 implement placeholder replacement: $1 = whole arg as ONE argument, $@ = each word as its own argument
- Supports double-quoted "$1"/"$@", single-quoted '$1'/'$@', and bare $1/$@ forms
- gateway/run.py handles quick_commands at lines ~17932-17996 and ~18401-18430, substituting user args via event.get_command_args().strip()
- gateway/run.py lines 18421-18430 document $1/$@ substitution with user_args from command arguments

## Concepts
- quick_commands
- shell argument substitution
- $1 $@ placeholders
- Hermes agent
- get_command_args

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
