---
type: FileRead
title: Read cli_info_mixin.py bang command and gateway status methods
description: Lines 470-529 of 1027, truncated
resource: agentmemory://observation/obs_mufcb19l_a69c740a1113
tags: ["Bang shell commands (! prefix)", "Command approval and safety gating", "Gateway status and platform configuration", "CLI mixin", "fileread"]
timestamp: 2026-09-24T09:39:03.075525+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read lines 470-529 of cli_info_mixin.py, revealing the bang command (! prefix) handler that executes shell commands outside the normal conversation turn, bypassing conversation_history and token accounting entirely. The method includes approval gating for dangerous commands and falls through to normal routing when bang mode is disabled (gateway/cron/API). The same file section also begins _show_gateway_status, which reports configured messaging platforms and their environment variables.

## Facts
- Bang commands are dispatched from the input loop before slash routing and before anything is queued for the agent, so they never become a turn: nothing touches conversation_history, zero tokens, role alternation/prompt caching untouched.
- Returns False when text is not a bang command or bang mode is disabled for gateway/cron contexts; gateway/cron/API route normally rather than becoming remote execution.
- Bare `!` prints USAGE_HINT and returns True; check_bang_approval returns a dict with "approved" key, and denied commands print a red error message and return True.
- run_bang_command executes with cwd resolved from session_id and writes output via _console_print(_rich_text_from_ansi(line)); non-zero exit codes print "[dim]! exited {exit_code}[/]".
- _show_gateway_status displays gateway and connected messaging platform status for Telegram (TELEGRAM_BOT_TOKEN), Discord (DISCORD_BOT_TOKEN), Slack (SLACK_BOT_TOKEN), and WhatsApp (WHATSAPP_ENABLED).
- File has 1027 total lines, 50959 bytes; read was truncated at line 529 with hint to use offset=530.
- References tests/hermes_cli/test_bang_shell_mode.py for bang shell mode tests.

## Concepts
- Bang shell commands (! prefix)
- Command approval and safety gating
- Gateway status and platform configuration
- CLI mixin

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 5 · Confidence: 1_
