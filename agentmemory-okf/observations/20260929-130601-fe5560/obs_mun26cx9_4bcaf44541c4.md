---
type: FileRead
title: Read bang_shell.py source
description: Interactive CLI `!command` shell mode implementation
resource: agentmemory://observation/obs_mun26cx9_4bcaf44541c4
tags: ["bang shell", "CLI shell mode", "approval gate", "session cwd", "fileread"]
timestamp: 2026-09-29T19:17:38.153834+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The file implements zero-token `!command` execution for the interactive CLI. It includes detection/parsing, session availability, working-directory resolution, and approval gating shared with the terminal tool. The displayed source was truncated partway through _bang_env.

## Facts
- File path is /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py
- DEFAULT_TIMEOUT is 120 seconds to avoid wedging the composer
- is_bang_command only treats a leading `!` after surrounding whitespace as shell mode
- parse_bang_command strips the leading bang and handles `!!` as a literal `!`
- bang_shell_enabled is false for gateway, API, and cron sessions
- resolve_bang_cwd prefers session cwd, then terminal env config cwd
- check_bang_approval reuses tools.terminal_tool._check_all_guards for local commands

## Concepts
- bang shell
- CLI shell mode
- approval gate
- session cwd

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 3 · Confidence: 1_
