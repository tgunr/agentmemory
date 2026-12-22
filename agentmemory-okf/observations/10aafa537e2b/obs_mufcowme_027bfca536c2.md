---
type: FileRead
title: Read bang_shell.py lines 80-141: bang command execution logic
description: hermes_cli/bang_shell.py guard check, env sanitization, and subprocess execution
resource: agentmemory://observation/obs_mufcowme_027bfca536c2
tags: ["subprocess execution", "bang commands", "shell=True command execution", "environment sanitization", "timeout and interrupt handling", "fileread"]
timestamp: 2026-09-24T09:49:50.240810+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read the tail of bang_shell.py showing how the Hermes CLI executes bang (!) commands locally. The code guards execution via _check_all_guards with a permissive fallback, sanitizes the environment to exclude provider API keys, and runs user-typed commands with shell=True while streaming output and handling timeouts and interrupts with distinct exit codes.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py
- Lines 80-86: imports _check_all_guards from tools.terminal_tool; falls back to approved=True if import fails; bang commands always run locally
- Lines 89-97: _bang_env() builds subprocess env via tools.environments.local.build_subprocess_env(), filtering Hermes-managed secrets
- Lines 100-141: run_bang_command() executes via subprocess.Popen(shell=True), streams stdout/stmerged through writer, handles TimeoutExpired (exit 124), KeyboardInterrupt (exit 130), launch failure (exit 127)
- File size: 6026 bytes, total_lines: 141, not truncated

## Concepts
- subprocess execution
- bang commands
- shell=True command execution
- environment sanitization
- timeout and interrupt handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
