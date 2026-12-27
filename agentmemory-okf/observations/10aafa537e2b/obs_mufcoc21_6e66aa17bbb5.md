---
type: FileRead
title: Read bang_shell.py shell mode module
description: /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py lines 1-80
resource: agentmemory://observation/obs_mufcoc21_6e66aa17bbb5
tags: ["bang shell mode", "CLI shell command execution", "terminal tool approval gate", "fileread"]
timestamp: 2026-09-24T09:49:23.589072+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of bang_shell.py, which implements bang shell mode for the Hermes CLI. The module allows users to run shell commands via ``!<command>`` syntax without consuming model tokens or entering conversation history. It is CLI-only by design, with security gates that disable it for gateway/API/cron sessions and reuse the terminal tool's approval system.

## Facts
- File implements ``!<command>`` shell mode for interactive CLI
- Bang commands run directly without invoking the model, costing zero tokens
- DEFAULT_TIMEOUT is 120 seconds
- is_bang_command() detects leading ``!`` after whitespace
- bang_shell_enabled() returns False for gateway, API, and cron sessions
- resolve_bang_cwd() mirrors terminal tool CWD resolution order
- check_bang_approval() reuses terminal tool's approval gate (_check_all_guards)
- File is 141 lines total, 6026 bytes, read was truncated at line 80

## Concepts
- bang shell mode
- CLI shell command execution
- terminal tool approval gate

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
