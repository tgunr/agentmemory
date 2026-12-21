---
type: CommandRun
title: substitute_args implementation and behavior inspection
description: hermes_cli/quick_command_args.py placeholder replacement logic
resource: agentmemory://observation/obs_muwewj05_acf07b82911a
tags: ["command template substitution", "shell placeholder expansion", "shlex.quote", "commandrun"]
timestamp: 2026-10-06T08:23:50.064974+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

Inspected the substitute_args function that replaces shell-style $1/$@ placeholders in command templates with a shell-quoted argument. Live testing confirmed the template containing "${1:-$PWD}" is left unchanged for both empty and non-empty arguments since it lacks a bare $1 or $@ placeholder.

## Facts
- Function substitute_args(cmd, arg) defined at line 38 of hermes_cli/quick_command_args.py
- Replaces "$1"/"$@" placeholders with shlex.quote(arg); quoted forms ("$1", '$1') replaced before bare forms; "$@" replaced before "$1" to avoid partial replacement
- Empty arg or empty cmd returns cmd unchanged
- Template '/usr/bin/python3 /x/audit_repo.py "${1:-$PWD}"' was not modified for empty or '/tmp/foo' arguments because ${1:-...} is not a bare $1/$@ placeholder

## Concepts
- command template substitution
- shell placeholder expansion
- shlex.quote

## Files
- `hermes_cli/quick_command_args.py`

_Importance: 4 · Confidence: 1_
