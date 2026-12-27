---
type: CommandRun
title: Grep imports and busy command handlers in cli_commands_mixin.py
description: hermes-cli CLI command mixin exploration
resource: agentmemory://observation/obs_muf8afao_c03be7025109
tags: ["CLI command handlers", "TUI busy indicator", "fast mode toggle", "Python imports", "hermes-cli", "commandrun"]
timestamp: 2026-09-24T07:46:36.140317+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal grep explored imports and command handlers in cli_commands_mixin.py, revealing _rich_text_from_ansi usage, _console_print calls, and three command handlers (/busy, /indicator, /fast) for managing CLI state and TUI behavior. This establishes how busy modes, indicator styles, and fast mode are handled in the Hermes CLI.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py
- Imports include argparse, rich, hermes_constants, hermes_state_ids, agent.turn_context, hermes_cli.cli_agent_setup_mixin, hermes_cli.browser_connect
- _rich_text_from_ansi imported at line 797 from cli module; console.print(_rich_text_from_ansi(text)) at line 798
- _console_print called at lines 1822 and 1833
- _handle_busy_command manages /busy [status|queue|steer|interrupt] and sets self.busy_input_mode
- _handle_indicator_command manages /indicator [kaomoji|emoji|unicode|ascii] and persists to config key display.tui_status_indicator
- _handle_fast_command toggles fast mode (OpenAI Priority Processing / Anthropic Fast Mode), session-scoped by default, --global persists agent.service_tier to config.yaml

## Concepts
- CLI command handlers
- TUI busy indicator
- fast mode toggle
- Python imports
- hermes-cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 5 · Confidence: 1_
