---
type: CommandRun
title: Bang shell feature references found in cli_info_mixin.py
description: grep for bang_shell_enabled/is_bang_command in hermes agent codebase
resource: agentmemory://observation/obs_mufcawv1_de3bca1e9f9f
tags: ["bang shell", "CLI command approval", "hermes_cli", "commandrun"]
timestamp: 2026-09-24T09:38:57.370673+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A terminal grep located the bang shell (shell command execution) feature gates in hermes_cli/cli_info_mixin.py, where is_bang_command and bang_shell_enabled are imported and used to control shell command approval. No other matches appeared outside cli_info_mixin.py in the searched directories.

## Facts
- hermes_cli/cli_info_mixin.py line 478 imports USAGE_HINT, bang_shell_enabled, check_bang_approval, is_bang_command
- Line 481 contains: if not is_bang_command(text):
- Line 483 contains: if not bang_shell_enabled():
- Search covered hermes_cli/, gateway/, tui_gateway/ excluding def lines and bang_shell.py; no other matches found

## Concepts
- bang shell
- CLI command approval
- hermes_cli

## Files
- `hermes_cli/cli_info_mixin.py`

_Importance: 4 · Confidence: 1_
