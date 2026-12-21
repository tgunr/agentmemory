---
type: Search
title: Searched for command handlers in hermes-agent CLI
description: Pattern matched command-to-handler mappings in cli.py
resource: agentmemory://observation/obs_mvwcly10_d1d1824a167f
tags: ["command handler dispatch", "CLI command routing", "search"]
timestamp: 2026-10-31T11:59:19.424710+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 4
confidence: 1
---
# Summary

A file search was run against the hermes-agent CLI to locate command handler registrations and unknown command handling. The results revealed a dispatch dictionary mapping command names to handler functions, with results truncated at 5 matches out of 21 total. This helps understand how the CLI routes commands to their implementations.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/cli.py with pattern "_handle_{|"unknown command|Unknown command"
- Found 21 total matches (lower bound), results truncated after 5
- Lines 1134-1138 show command handler mappings including plugins, stop, agents, bg, queue, steer, moa
- Handler names include _cmd_plugins, _handle_stop_command, _handle_agents_command, _handle_background_command, _cmd_queue, _cmd_steer, _cmd_moa
- Some handlers are marked with True/False flags likely indicating whether they require agent context

## Concepts
- command handler dispatch
- CLI command routing

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
