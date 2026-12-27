---
type: file_write
title: Created quick_command_args.py for exec dispatch argument substitution
description: hermes_cli utility module
resource: agentmemory://observation/obs_mu6x4ttz_f09c72ee2003
tags: ["shell argument substitution", "shlex.quote", "quick_commands exec dispatch", "file_write"]
timestamp: 2026-09-18T12:12:09.861363+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

Created a new Python utility module for argument substitution in quick command exec dispatch. The substitute_quick_command_args function safely replaces $1 and $@ placeholders with shell-quoted user arguments before snippets reach the subprocess shell, preventing silent argument dropping. It handles quoted and bare placeholder forms and is shared by three dispatch paths in the Hermes CLI.

## Facts
- New file created at /Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py (1417 bytes)
- Function substitute_quick_command_args(cmd, arg) replaces $1/$@ placeholders before shell execution
- Handles quoted forms ("$1", '$1', "$@", '$@') and bare forms using shlex.quote()
- Shared across cli.py, gateway/run_inbound.py, and tui_gateway/methods_tools.py dispatch paths
- Lint check passed, file verified after write

## Concepts
- shell argument substitution
- shlex.quote
- quick_commands exec dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`

_Importance: 5 · Confidence: 1_
