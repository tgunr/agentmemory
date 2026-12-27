---
type: CommandRun
title: Grep found command-handling constants in methods_tools.py
description: Searched for _PENDING_INPUT_COMMANDS and _WORKER_BLOCKED_COMMANDS usage
resource: agentmemory://observation/obs_mt38jmgb_ebc241a9ad7f
tags: ["slash command processing", "pending input commands", "worker blocked commands", "コマンド処理", "commandrun"]
timestamp: 2026-08-21T17:40:48.872860+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

A terminal grep located three references to command-control constants in methods_tools.py. Lines 1165 and 1178 use _PENDING_INPUT_COMMANDS and _WORKER_BLOCKED_COMMANDS to gate slash-command processing, while line 1150 documents the slash worker relationship. This reveals where pending-input and worker-blocked command sets are consulted during TUI command handling.

## Facts
- grep searched /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py for _PENDING_INPUT_COMMANDS and _WORKER_BLOCKED_COMMANDS
- Match at line 1150: comment referencing _PENDING_INPUT_COMMANDS definition about slash worker
- Match at line 1165: checks if _cmd_base in _PENDING_INPUT_COMMANDS
- Match at line 1178: checks if _cmd_base in _WORKER_BLOCKED_COMMANDS

## Concepts
- slash command processing
- pending input commands
- worker blocked commands
- コマンド処理

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
