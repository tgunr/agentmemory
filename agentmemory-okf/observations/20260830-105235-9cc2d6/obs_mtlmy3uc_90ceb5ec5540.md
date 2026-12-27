---
type: CommandRun
title: Slash command and /model handling investigation
description: Searched Hermes agent codebase for slash command dispatch and /model switch logic
resource: agentmemory://observation/obs_mtlmy3uc_90ceb5ec5540
tags: ["slash commands", "command.dispatch", "model switch", "Hermes CLI", "TUI gateway", "commandrun"]
timestamp: 2026-09-03T14:43:50.386331+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep to determine if slash commands can trigger other slash commands and to locate /model handling. Found command.dispatch in methods_tools.py and /model implementation in cli.py that queues model-switch notes and persists them to the session database. The investigation confirms /model is a slash command handled through a shared model-switch code path used by both CLI and TUI.

## Facts
- command.dispatch handler is defined at line 500 in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- /model slash command queues a model-switch note (cli.py line 3887)
- Slash commands listed include /help, /model gpt-4, /q (cli.py line 4931)
- Model/provider changes via /model and TUI share the same code path (cli.py line 5072)
- hermes_cli.model_switch module provides resolve_startup_model_route and format_model_for_display (cli.py lines 5376, 6537)
- _persist_model_switch_to_session persists session-scoped /model switches to session DB row (cli.py line 9276)

## Concepts
- slash commands
- command.dispatch
- model switch
- Hermes CLI
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
