---
type: FileRead
title: Read cli_info_mixin.py around bang shell and gateway status
description: Lines 465-540 of hermes_cli/cli_info_mixin.py
resource: agentmemory://observation/obs_mun1z5sp_eb399f5d3c08
tags: ["CLI mixin", "bang shell mode", "gateway status", "fileread"]
timestamp: 2026-09-29T19:12:02.324358+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The read covered CLI mixin methods for busy inline command dispatch, ! shell handling, and gateway status display. It confirms bang commands bypass normal turn processing and approval is checked before execution.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py
- handle_busy_inline_commands delegates to _busy_inline_command for "bg" and "btw".
- handle_bang_shell validates is_bang_command and bang_shell_enabled, parses command, checks approval, runs it, and prints exit code.
- Bang shell is disabled in gateway/cron/API contexts.
- _show_gateway_status loads gateway config and prints platform status for Telegram, Discord, Slack, and WhatsApp.

## Concepts
- CLI mixin
- bang shell mode
- gateway status

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 3 · Confidence: 1_
