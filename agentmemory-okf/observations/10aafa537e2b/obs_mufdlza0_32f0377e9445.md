---
type: Search
title: Grep bang shell command handling in hermes_cli
description: Locating bang-shell dispatch logic across the Hermes agent CLI
resource: agentmemory://observation/obs_mufdlza0_32f0377e9445
tags: ["bang shell", "CLI command dispatch", "shell command parsing", "CLI mixin architecture", "search"]
timestamp: 2026-09-24T10:15:33.330443+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A grep searched for bang-shell command handling in the hermes-agent CLI and surfaced a dedicated bang_shell.py module plus call sites in three CLI mixins. This maps how leading-bang input is detected, parsed, authorized, and executed across modal and TUI runtime paths, which is useful for tracing shell-command behavior.

## Facts
- hermes_cli/bang_shell.py:23 defines is_bang_command(text: Optional[str]) -> bool
- hermes_cli/bang_shell.py:32 defines parse_bang_command(text: str) -> str, which returns the text after a leading bang stripped, or an empty string if not a bang command
- hermes_cli/bang_shell.py:41 defines bang_shell_enabled() -> bool; line 6 notes gateway/API/cron sessions have their own shells and no composer
- hermes_cli/cli_info_mixin.py:467 defines handle_bang_shell(self, text: str) -> bool, using is_bang_command, bang_shell_enabled, check_bang_approval, parse_bang_command, resolve_bang_cwd, and run_bang_command
- hermes_cli/cli_modal_mixin.py:143 calls self.handle_bang_shell(text)
- hermes_cli/cli_tui_runtime_mixin.py:102 calls self.handle_bang_shell(user_input)

## Concepts
- bang shell
- CLI command dispatch
- shell command parsing
- CLI mixin architecture

## Files
- `hermes_cli/bang_shell.py`
- `hermes_cli/cli_info_mixin.py`
- `hermes_cli/cli_modal_mixin.py`
- `hermes_cli/cli_tui_runtime_mixin.py`

_Importance: 2 · Confidence: 1_
