---
type: Error
title: Terminal tool called with wrong parameter name
description: Attempted to read ProjectSwitcher file via terminal
resource: agentmemory://observation/obs_muo0ie9q_59c5fe35f504
tags: ["terminal tool parameter error", "shell command execution", "error"]
timestamp: 2026-09-30T11:18:46.715799+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

A shell command to read the first 160 lines of the ProjectSwitcher component failed because the terminal tool was invoked with 'code' instead of 'command'. The file path target is src/app/chat/sidebar/project-dropdown-switcher.tsx within the desktop app directory.

## Facts
- Tool 'terminal' received a 'code' parameter but requires 'command' for shell commands
- Intended command: sed -n 1,160p src/app/chat/sidebar/project-dropdown-switcher.tsx in ~/.hermes/hermes-agent/apps/desktop
- Error message: terminal received a 'code' parameter, but it requires a shell command in 'command'
- Suggested fix: Use execute_code(code=...) for Python, or terminal(command=...) for shell

## Concepts
- terminal tool parameter error
- shell command execution

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 2 · Confidence: 1_
