---
type: FileRead
title: Read gateway/bang_shell.py shell-mode module
description: Inspected implementation of !<command> shell execution for non-CLI Hermes surfaces
resource: agentmemory://observation/obs_muflxt2u_ddefda16fc2d
tags: ["shell command execution", "bang command parsing", "environment variable sanitization", "terminal tool approval guards", "fileread"]
timestamp: 2026-09-24T14:08:42.100110+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 5
confidence: 1
---
# Summary

Read gateway/bang_shell.py to understand how the gateway handles !<command> shell submissions. The module parses leading-bang text, runs commands through the terminal tool's approval gate, sanitizes the environment of API keys and secrets, executes via subprocess.Popen, and returns merged output as plain text to the caller without appending to the agent transcript.

## Facts
- gateway/bang_shell.py implements bang shell mode for gateway platforms (WebUI, Telegram, Discord, sidecar JSON-RPC) without consuming a model turn
- Key functions: is_bang_command, parse_bang_command, _gateway_env, check_bang_approval, run_bang_command
- DEFAULT_TIMEOUT = 120; run_bang_command returns (exit_code, merged_output) tuple
- _gateway_env reuses tools.environments.local.build_subprocess_env, falling back to a stripped env that removes OPENAI_API_KEY, ANTHROPIC_API_KEY, OPENROUTER_API_KEY, ABACUS_API_KEY, KILO_API_KEY, OPENAI_COMPATIBLE_API_KEY, API_KEY, SECRET, TOKEN
- check_bang_approval reuses tools.terminal_tool._check_all_guards with has_host_access=False, falling back to approved=True if the gate cannot be imported
- parse_bang_command treats bare ``!`` as empty and ``!!`` as a literal shell history-expansion bang

## Concepts
- shell command execution
- bang command parsing
- environment variable sanitization
- terminal tool approval guards

## Files
- `gateway/bang_shell.py`

_Importance: 5 · Confidence: 1_
