---
type: FileRead
title: Read cli_info_mixin.py methods (lines 460-560)
description: Inspected background command, bang shell, and gateway status handlers
resource: agentmemory://observation/obs_mufmssvx_11845a226207
tags: ["CLI mixin", "bang shell", "gateway status", "fileread"]
timestamp: 2026-09-24T14:32:48.186653+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 3
confidence: 1
---
# Summary

This read covered CLI mixin methods for inline background command handling, bang shell execution, and gateway status display. The code confirms bang commands are handled before normal routing and that gateway status reporting depends on load_gateway_config.

## Facts
- _should_handle_background_command_inline delegates to _busy_inline_command for "bg" and "btw" commands.
- handle_bang_shell parses and validates ! commands, checks approval, runs them via run_bang_command, and returns False when disabled in gateway/cron/API contexts.
- _show_gateway_status loads gateway configuration and prints messaging platform configuration/status.

## Concepts
- CLI mixin
- bang shell
- gateway status

## Files
- `~/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`

_Importance: 3 · Confidence: 1_
