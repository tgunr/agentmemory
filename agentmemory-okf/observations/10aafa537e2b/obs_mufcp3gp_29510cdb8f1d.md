---
type: Search
title: Found bang_shell command handling code in hermes_cli
description: Searched gateway/, tui_gateway/, hermes_cli/ for bang_shell references
resource: agentmemory://observation/obs_mufcp3gp_29510cdb8f1d
tags: ["bang shell command handling", "hermes_cli TUI command processing", "search"]
timestamp: 2026-09-24T09:49:59.111780+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A grep search located all bang_shell-related code in the hermes-cli package. The bang shell feature allows executing shell commands from the TUI via bang (!) prefix, with handlers in cli_info_mixin.py invoked from modal and TUI runtime mixins. Core logic lives in hermes_cli/bang_shell.py including command detection and enablement checks.

## Facts
- handle_bang_shell defined in hermes_cli/cli_info_mixin.py:467
- cli_info_mixin.py imports USAGE_HINT, bang_shell_enabled, check_bang_approval, is_bang_command from hermes_cli.bang_shell
- handle_bang_shell called in hermes_cli/cli_modal_mixin.py:143 and hermes_cli/cli_tui_runtime_mixin.py:102
- is_bang_command defined in hermes_cli/bang_shell.py:23; bang_shell_enabled defined at line 41

## Concepts
- bang shell command handling
- hermes_cli TUI command processing

## Files
- `hermes_cli/cli_info_mixin.py`
- `hermes_cli/cli_modal_mixin.py`
- `hermes_cli/cli_tui_runtime_mixin.py`
- `hermes_cli/bang_shell.py`

_Importance: 5 · Confidence: 1_
