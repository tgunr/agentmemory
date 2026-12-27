---
type: FileRead
title: Read tui_gateway/methods_tools.py lines 1115-1280
description: Terminal sed excerpt of slash command and compression error handling
resource: agentmemory://observation/obs_mt4dr7pd_fb016cc07b20
tags: ["slash command routing", "compression lock handling", "TUI gateway", "skill bundles", "fileread"]
timestamp: 2026-08-22T12:54:27.261096+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

The excerpt shows the tail of a compression handler followed by the slash.exec implementation. It documents command routing rules for live output, pending-input commands, blocked worker commands, and skill bundle commands. The displayed output was truncated during the skill_commands section.

## Facts
- CompressionLockHeld is handled as a successful no-op and returns describe_compression_lock_skip output.
- Other compression exceptions call finalize_context_engine_compression_notification with committed=False and return error 5009.
- slash.exec parses the command into base and argument, then checks _live_slash_command_output first.
- _PENDING_INPUT_COMMANDS are routed directly to command.dispatch.
- _WORKER_BLOCKED_COMMANDS blocks snapshot restore/rewind with error 4018.
- Skill bundle commands are resolved and routed to command.dispatch when applicable.

## Concepts
- slash command routing
- compression lock handling
- TUI gateway
- skill bundles

## Files
- `tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
