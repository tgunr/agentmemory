---
type: FileRead
title: Read TUI gateway methods file showing reload.env and commands.catalog handlers
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py lines 245-294
resource: agentmemory://observation/obs_mt39nitu_b0868b637f1a
tags: ["TUI gateway methods", "slash command registry", "environment reload", "Python decorators", "fileread"]
timestamp: 2026-08-21T18:11:50.414823+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read the TUI gateway methods file showing two decorated method handlers: reload.env which refreshes environment variables without restarting the TUI, and commands.catalog which builds categorized slash command metadata from COMMAND_REGISTRY. The file is 2588 lines long and the read was truncated at line 294, with a hint to continue at offset=295.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Total lines: 2588, file size: 101056 bytes, read was truncated at line 294
- @method("reload.env") handler at lines 247-265 re-reads ~/.hermes/.env via hermes_cli.config.reload_env
- reload.env returns _ok with updated count or _err with code 5015 on exception
- @method("commands.catalog") handler at lines 268-294 builds categorized slash command metadata from COMMAND_REGISTRY
- commands.catalog skips commands in _TUI_HIDDEN or with gateway_only flag

## Concepts
- TUI gateway methods
- slash command registry
- environment reload
- Python decorators

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
