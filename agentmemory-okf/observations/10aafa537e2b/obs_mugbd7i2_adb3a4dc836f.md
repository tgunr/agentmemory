---
type: FileRead
title: Read cli_output.py CLI output helpers
description: First 60 of 82 lines from hermes_cli/cli_output.py
resource: agentmemory://observation/obs_mugbd7i2_adb3a4dc836f
tags: ["CLI output helpers", "prompt_toolkit", "TTY input", "hermes_cli", "fileread"]
timestamp: 2026-09-25T02:00:31.031926+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Read the first 60 lines of cli_output.py, which defines shared CLI output helpers for setup/config wizards including colorized print functions and a TTY-aware line_input prompt. The file imports from hermes_cli.colors and hermes_cli.secret_prompt, and line_input falls back to built-in input when prompt_toolkit is unavailable or stdin/stdout is redirected. Output was truncated, with 22 more lines remaining.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py
- Defines shared CLI output helpers: print_info, print_success, print_warning, print_error, print_header, print_truncated, line_input
- Imports Colors/color from hermes_cli.colors and masked_secret_prompt from hermes_cli.secret_prompt
- line_input uses prompt_toolkit for TTY input with fallback to built-in input when stdin/stdout is redirected
- Output truncated at line 60 of 82 total lines; hint suggests offset=61 to continue

## Concepts
- CLI output helpers
- prompt_toolkit
- TTY input
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py`

_Importance: 2 · Confidence: 1_
