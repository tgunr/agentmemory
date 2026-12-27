---
type: Search
title: Located `_substitute_quick_command_args` definition
description: In tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mtfb9mxf_a175210a089c
tags: ["quick command args substitution", "shell quoting", "placeholder replacement", "search"]
timestamp: 2026-08-30T04:30:15.890319+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

A search for `_substitute_quick_command_args` in `methods_tools.py` found the function definition at line 14 plus 6 other references. The function substitutes quick-command placeholders ($1/$@) with a shell-quoted argument, accounting for quoted forms in config.

## Facts
- Function `_substitute_quick_command_args(cmd: str, arg: str) -> str` is defined at line 14 of `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- Docstring: returns cmd with $1/$@ replaced by the shell-quoted arg
- Config may wrap $1 in quotes (e.g. "...$1" or '$1'); replacement handles that
- Search returned 7 total matches across the file

## Concepts
- quick command args substitution
- shell quoting
- placeholder replacement

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
