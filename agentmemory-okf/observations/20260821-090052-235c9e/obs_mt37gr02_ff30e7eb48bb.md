---
type: CommandRun
title: Test _substitute_quick_command_args placeholder substitution
description: Verified $1 argument substitution behavior via Python snippet
resource: agentmemory://observation/obs_mt37gr02_ff30e7eb48bb
tags: ["command argument substitution", "shell quoting", "Python function unit testing", "commandrun"]
timestamp: 2026-08-21T17:10:35.178509+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A Python test snippet exercised _substitute_quick_command_args with three cases: a command containing a $1 placeholder, a command with no placeholder and empty argument, and a command with no placeholder and non-empty argument. The function correctly substitutes $1 with a shell-quoted argument and returns commands unchanged when no placeholder is present. All tests passed successfully.

## Facts
- Function _substitute_quick_command_args imported from tui_gateway.methods_tools
- Command 'python3 /path/to/script.py "$1"' with arg 'hello world' → 'python3 /path/to/script.py "'hello world"'"
- Command 'echo no placeholder' with arg '' → unchanged 'echo no placeholder'
- Command 'echo simple' with arg 'hello world' → unchanged 'echo simple'
- All 3 test cases passed, exit code 0, no errors

## Concepts
- command argument substitution
- shell quoting
- Python function unit testing

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
