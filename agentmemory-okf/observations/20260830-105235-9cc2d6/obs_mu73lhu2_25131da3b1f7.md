---
type: CommandRun
title: Test shell argument substitution in hermes_cli quick commands
description: Ran in ~/.hermes/hermes-agent venv to validate substitute_quick_command_args quoting behavior
resource: agentmemory://observation/obs_mu73lhu2_25131da3b1f7
tags: ["Shell argument substitution", "Quick command argument substitution", "Shell quoting/escaping", "hermes_cli.quick_command_args", "commandrun"]
timestamp: 2026-09-18T15:13:05.157072+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Validated that substitute_quick_command_args correctly handles shell quoting for various $1/$@ patterns when injecting user-provided arguments into shell commands, including arguments with special characters like backticks, environment variable references, and nested quotes. All test cases passed, confirming safe argument substitution.

## Facts
- Executed .venv/bin/python in ~/.hermes/hermes-agent testing hermes_cli.quick_command_args.substitute_quick_command_args
- Tested tail patterns: "$1", $1, '$1', "$@", "$1" with argument PROMPT containing backticks, $HOME, double quotes, and @url: prefix
- All 5 probes returned exit code 0 with correct stdout and empty stderr
- Special characters (backticks, $HOME, quotes) were properly shell-escaped in output
- "$@" with "a b c" correctly split into three separate arguments
- Empty string argument with "$1" produced empty output line

## Concepts
- Shell argument substitution
- Quick command argument substitution
- Shell quoting/escaping
- hermes_cli.quick_command_args

## Files
- `hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
