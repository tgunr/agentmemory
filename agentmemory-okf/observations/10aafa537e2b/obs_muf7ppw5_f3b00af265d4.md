---
type: FileRead
title: Shared quick command $1/$@ substitution utility read
description: hermes_cli/quick_command_args.py contains substitute_quick_command_args for exec dispatch
resource: agentmemory://observation/obs_muf7ppw5_f3b00af265d4
tags: ["shell argument substitution", "quick_commands dispatch", "shlex quoting", "$1 $@ expansion", "fileread"]
timestamp: 2026-09-24T07:30:30.097377+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read the shared substitution module used by three quick command dispatch paths. It centralizes $1/$@ shell argument expansion to prevent unexpanded args from reaching subprocess.run, which previously caused empty argv and 4018/4020 dispatch errors. The module deliberately lives in one location because refactors have repeatedly lost duplicated copies.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py
- Function substitute_quick_command_args(cmd, arg) replaces $1/$@ with shlex.quote(arg) output
- Three dispatch paths must call this before subprocess.run(cmd, shell=True): cli.py _run_quick_command, gateway/run_inbound.py _hm_dispatch_quick_and_plugin_commands, tui_gateway/methods_tools.py _dispatch_quick
- Without expansion, $1/$@ reach shell unexpanded, causing empty argv and confusing 4018/4020 errors
- Logic replaces quoted forms "$1"/"$@" and '$1'/'$@' before bare $1/$@ to avoid nested quoting issues
- Catches ValueError from shlex.split on unbalanced quotes and falls back to quoted_one
- File is 45 lines, 2026 bytes, kept in one place because refactors repeatedly dropped site-local copies

## Concepts
- shell argument substitution
- quick_commands dispatch
- shlex quoting
- $1 $@ expansion

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
