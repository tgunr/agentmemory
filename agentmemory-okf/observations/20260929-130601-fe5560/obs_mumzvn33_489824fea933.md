---
type: FileRead
title: Read bang_shell.py implementation
description: Examining the implementation of shell command execution for the Hermes CLI
resource: agentmemory://observation/obs_mumzvn33_489824fea933
tags: ["subprocess management", "environment sanitization", "shell execution", "error handling", "fileread"]
timestamp: 2026-09-29T18:13:18.877283+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The agent inspected the source code for bang command execution. This reveals how the CLI handles subprocesses, environment variable sanitization for security, and error reporting for user-typed shell commands.

## Facts
- The _bang_env function uses build_subprocess_env from tools.environments.local to ensure secrets are filtered.
- run_bang_command uses subprocess.Popen with shell=True because the commands are human-typed.
- The function streams merged stdout/stderr to a writer (defaulting to print).
- Error handling includes specific exit codes for command failures (127), timeouts (124), and interrupts (130).

## Concepts
- subprocess management
- environment sanitization
- shell execution
- error handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
