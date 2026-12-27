---
type: CommandRun
title: Searched bang shell usage in hermes_cli
description: Grep for "bang" and bang_shell references across Python files
resource: agentmemory://observation/obs_mun1yvs6_e1ec388cf2b8
tags: ["bang shell", "CLI mixins", "command dispatch", "commandrun"]
timestamp: 2026-09-29T19:11:49.348100+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

A code search identified where bang-shell handling is implemented and invoked across the CLI mixins. The main integration point is cli_info_mixin.handle_bang_shell, which is called by cli_modal_mixin and cli_tui_runtime_mixin, while most other matches are incidental bang-related references.

## Facts
- Files containing "bang": relaunch.py, _launchers.py, cli_info_mixin.py, cli_tui_mixin.py, cli_modal_mixin.py, cli_tui_runtime_mixin.py, linux_desktop_entry.py, bang_shell.py.
- bang_shell references: cli_info_mixin.py defines handle_bang_shell; cli_modal_mixin.py and cli_tui_runtime_mixin.py call it.
- cli_info_mixin.py imports USAGE_HINT, bang_shell_enabled, check_bang_approval, and is_bang_command from hermes_cli.bang_shell.
- bang_shell.py notes gateway/API/cron sessions use their own shells and no composer; defines bang_shell_enabled.

## Concepts
- bang shell
- CLI mixins
- command dispatch

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_runtime_mixin.py`

_Importance: 2 · Confidence: 1_
