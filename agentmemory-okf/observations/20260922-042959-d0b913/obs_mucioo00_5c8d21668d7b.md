---
type: Error
title: Terminal tool rejected 'code' parameter, requires 'command'
description: Shell command attempt to inspect settings.toml provider config
resource: agentmemory://observation/obs_mucioo00_5c8d21668d7b
tags: ["terminal tool parameter error", "shell command execution", "settings.toml configuration inspection", "error"]
timestamp: 2026-09-22T10:14:18.238073+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

The agent attempted to run shell commands via the terminal tool using the wrong parameter name ('code' instead of 'command'). The tool rejected the call with an error explaining the correct parameter usage and suggesting execute_code for Python. The intended operation was to inspect the Kilo provider block in settings.toml, specifically looking at lines 65-75 and api_type settings to diagnose an empty id issue.

## Facts
- Tool used: terminal
- Incorrect parameter passed: code
- Required parameter: command
- Error message: terminal received a 'code' parameter, but it requires a shell command in 'command'. Use execute_code(code=...) for Python; for shell, retry as terminal(command=...).
- Target file: /Users/davec/.openwarp/settings.toml
- Intended commands: sed -n '65,75p' and grep for api_type and provider ids

## Concepts
- terminal tool parameter error
- shell command execution
- settings.toml configuration inspection

## Files
- `/Users/davec/.openwarp/settings.toml`

_Importance: 2 · Confidence: 1_
