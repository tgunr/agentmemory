---
type: CommandRun
title: Test _substitute_quick_command_args reveals quoting bug
description: Python test of argument substitution in tui_gateway.methods_tools
resource: agentmemory://observation/obs_mt37dpuh_ad1fed0ef16b
tags: ["shell command argument substitution", "quick command args quoting", "$1 $@ placeholder replacement", "commandrun"]
timestamp: 2026-08-21T17:08:13.718403+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 6
confidence: 1
---
# Summary

A Python test script exercised _substitute_quick_command_args with four shell command templates. Tests involving $1 and $@ failed because the function wraps substituted arguments in single quotes while retaining the surrounding double quotes (producing echo "'hello world'" instead of echo 'hello world'). The no-argument and simple passthrough cases succeeded. This indicates a quoting/escaping bug in how quick command arguments are substituted into shell commands.

## Facts
- Command: python3 script importing _substitute_quick_command_args from /Users/davec/.hermes/hermes-agent
- Test 1: cmd='echo "$1"' arg='hello world' produced 'echo "\\'hello world\\'"' but expected 'echo \\'hello world\\'' — FAIL
- Test 2: cmd='python3 script.py "$1"' arg='Plan for building a app' produced 'python3 script.py "\\'Plan for building a app\\'"' — PASS (no crash)
- Test 3: cmd='echo "$@"' arg='test args' produced 'echo "\\'test args\\'"' but expected 'echo \\'test args\\'' — FAIL
- Test 4: cmd='echo no-arg' arg='' produced 'echo no-arg' — PASS
- Exit code 0, no error; 2 tests passed, 2 failed

## Concepts
- shell command argument substitution
- quick command args quoting
- $1 $@ placeholder replacement

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
