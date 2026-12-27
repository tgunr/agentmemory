---
type: FileRead
title: Read cli_output.py shared CLI output helpers
description: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py
resource: agentmemory://observation/obs_mugdjljw_bdc90a7258eb
tags: ["CLI output helpers", "TTY input fallback", "capped listing footer", "fileread"]
timestamp: 2026-09-25T03:01:28.409856+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

Read the first 50 lines of cli_output.py, a module providing colorized CLI output helpers and a TTY-aware line input function used by setup/config wizards. The file was truncated, so lines 51-82 were not read. This is routine inspection of existing helper code.

## Facts
- File contains shared CLI output helpers (print_* + prompt()) for setup/config wizards
- Defines print_info, print_success, print_warning, print_error, print_header using hermes_cli.colors
- Defines print_truncated for capped listings with exact hidden row count or unknown-more semantics
- Defines line_input for non-secret TTY text input, falling back to built-in input for redirected stdin/stdout
- Imports masked_secret_prompt from hermes_cli.secret_prompt but it is not used in the visible portion
- Total lines: 82, file size: 3036 bytes, read was truncated at line 50

## Concepts
- CLI output helpers
- TTY input fallback
- capped listing footer

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py`

_Importance: 2 · Confidence: 1_
