---
type: CommandRun
title: Viewed hermes_cli/bang_shell.py interactive shell mode implementation
description: Ran sed to print first 60 lines of the bang shell module
resource: agentmemory://observation/obs_mufcamzq_8c7958fb6cba
tags: ["bang shell mode", "interactive CLI", "remote execution surface", "environment variable gating", "commandrun"]
timestamp: 2026-09-24T09:38:44.579910+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The user inspected the first 60 lines of hermes_cli/bang_shell.py, which implements the bang (``!``) shell mode for Hermes's interactive CLI. The module runs shell commands directly without model involvement, is gated off for gateway/API/cron sessions, and uses a 120-second default timeout for safety.

## Facts
- File path: ~/.hermes/hermes-agent/hermes_cli/bang_shell.py
- Implements ``!<command>`` shell mode for the interactive CLI; runs directly in session working directory without invoking the model
- Bang commands cost zero tokens and cannot perturb role alternation or prompt cache; CLI-only by design
- Gateway/API/cron sessions excluded via HERMES_GATEWAY_SESSION, HERMES_CRON_SESSION, and HERMES_SESSION_PLATFORM env vars to avoid remote-execution surface
- DEFAULT_TIMEOUT = 120 seconds to prevent accidental long-running commands from wedging the composer
- Key functions: is_bang_command, parse_bang_command, bang_shell_enabled, resolve_bang_cwd
- Bare ``!`` yields empty command; ``!!`` passes a literal ``!`` to the user's shell for history expansion

## Concepts
- bang shell mode
- interactive CLI
- remote execution surface
- environment variable gating

## Files
- `~/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
