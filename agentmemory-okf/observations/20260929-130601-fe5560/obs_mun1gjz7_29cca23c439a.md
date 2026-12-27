---
type: discovery
title: Mapped persist and bang shell call sites in Hermes agent codebase
description: grep results for persistence functions in prompt_turn.py and bang shell command handlers in hermes_cli/
resource: agentmemory://observation/obs_mun1gjz7_29cca23c439a
tags: ["prompt turn persistence", "bang shell command handling", "hermes_cli mixin architecture", "discovery"]
timestamp: 2026-09-29T18:57:34.241171+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a Python script using subprocess grep to locate persistence-related code in tui_gateway/prompt_turn.py and bang shell command dispatchers across hermes_cli/. The results reveal where user message persistence is anchored (_persist_user_message_idx, _persisted_turn_receipt) and how bang shell commands flow through cli_info_mixin, cli_modal_mixin, cli_tui_runtime_mixin, and bang_shell.py. Two SyntaxWarnings were emitted due to unescaped pipe characters in the grep regex patterns.

## Facts
- prompt_turn.py persist-related matches at lines 505, 549, 571, 618, 711, 716-727, 730, 790, 810-877, 989-990, 1047-1051, 1113 including _persisted_turn_receipt, _persist_live_session_runtime, _persist_live_session_system_prompt
- handle_bang_shell defined at cli_info_mixin.py:469, called at cli_modal_mixin.py:143 and cli_tui_runtime_mixin.py:102
- bang_shell_enabled defined at bang_shell.py:41, run_bang_command defined at bang_shell.py:100, called at cli_info_mixin.py:502
- SyntaxWarning: "\|" is an invalid escape sequence in grep patterns, should use "\\|" or raw strings

## Concepts
- prompt turn persistence
- bang shell command handling
- hermes_cli mixin architecture

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
