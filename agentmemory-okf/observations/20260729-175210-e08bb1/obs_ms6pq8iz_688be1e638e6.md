---
type: CommandRun
title: UI Test Execution Timeout
description: Attempting to run npm run test:ui in desktop application directory
resource: agentmemory://observation/obs_ms6pq8iz_688be1e638e6
tags: ["npm test", "bash syntax error", "pyenv virtualenv hook", "process timeout", "commandrun"]
timestamp: 2026-07-29T23:25:27.074665+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 4
confidence: 1
---
# Summary

The attempt to run UI tests in the desktop app directory failed due to a process timeout. Additionally, the shell environment reported syntax errors related to pyenv and bash precmd_functions during the command execution.

## Facts
- Command attempted: cd ~/.hermes/hermes-agent/apps/desktop && npm run test:ui 2&1 | tail -10
- The process timed out after 60 seconds (clamped from 180s request)
- Bash syntax errors detected in the environment setup (precmd_functions/pyenv_virtualenv_hook)

## Concepts
- npm test
- bash syntax error
- pyenv virtualenv hook
- process timeout

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
