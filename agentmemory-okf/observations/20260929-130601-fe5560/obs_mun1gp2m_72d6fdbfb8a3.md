---
type: FileRead
title: cli_info_mixin.py lines 460-529: bang shell and gateway status
description: Inspecting busy-inline command handling, handle_bang_shell, and gateway status display
resource: agentmemory://observation/obs_mun1gp2m_72d6fdbfb8a3
tags: ["bang shell command", "busy inline command dispatch", "gateway status", "fileread"]
timestamp: 2026-09-29T18:57:40.748204+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read a section of the CLI info mixin covering busy-inline command dispatch for steer/queue/bg/btw, the bang shell handler that executes ! commands without touching conversation history, and the gateway status display. The bang handler is intentionally bypassed in gateway/cron contexts to avoid remote execution.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py (1029 total lines)
- _should_handle_steering_command_inline dispatches steer/queue busy commands via _busy_inline_command
- _should_handle_background_command_inline dispatches bg/btw busy commands via _busy_inline_command
- handle_bang_shell runs !<command> submissions before slash routing; returns False if not a bang command or bang mode disabled (gateway/cron), so caller routes normally
- Bang shell uses check_bang_approval, resolve_bang_cwd, run_bang_command; bare ! prints USAGE_HINT; non-zero exit prints "! exited {code}"
- _show_gateway_status prints platform configuration table for Telegram, Discord, Slack, WhatsApp

## Concepts
- bang shell command
- busy inline command dispatch
- gateway status

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 4 · Confidence: 1_
