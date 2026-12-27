---
type: FileRead
title: Read gateway bang shell module
description: ~/.hermes/hermes-agent/gateway/bang_shell.py
resource: agentmemory://observation/obs_mufmpwj2_a404db1d2da4
tags: ["bang shell mode", "gateway shell execution", "subprocess execution", "environment secret filtering", "command approval gate", "fileread"]
timestamp: 2026-09-24T14:30:32.936785+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

Read the gateway bang_shell.py module that handles shell command execution for chat and desktop/dashboard platforms. It parses leading-! commands, sanitizes the environment of API keys and secrets, runs commands through the terminal tool's approval gate, and executes them via subprocess, returning exit code and merged output as plain text.

## Facts
- File implements ``!`` shell-mode for non-CLI Hermes surfaces (WebUI, Telegram, Discord, sidecar JSON-RPC)
- Returns merged shell output as plain text without consuming a model turn
- Functions: is_bang_command, parse_bang_command, _gateway_env, check_bang_approval, run_bang_command
- DEFAULT_TIMEOUT is 120 seconds
- _gateway_env filters secrets like OPENAI_API_KEY, ANTHROPIC_API_KEY, SECRET, TOKEN, falling back to stripped env
- check_bang_approval reuses tools.terminal_tool._check_all_guards with has_host_access=False
- run_bang_command uses subprocess.Popen with optional cwd and Windows creation flags via hermes_cli._subprocess_compat

## Concepts
- bang shell mode
- gateway shell execution
- subprocess execution
- environment secret filtering
- command approval gate

## Files
- `~/.hermes/hermes-agent/gateway/bang_shell.py`

_Importance: 3 · Confidence: 1_
