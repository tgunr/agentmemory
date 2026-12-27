---
type: CommandRun
title: Found process_command usage in slash_worker.py
description: Searched Hermes agent codebase for command dispatch patterns
resource: agentmemory://observation/obs_mt4bhfn4_a42eec000f8d
tags: ["command dispatch", "slash command handler", "cli.process_command", "commandrun"]
timestamp: 2026-08-22T11:50:51.753926+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Ran a grep command to locate command dispatch logic in the Hermes agent codebase. Found that slash_worker.py delegates command processing via cli.process_command(cmd) at line 113, but neither tui_gateway/cli.py nor hermes_cli/cli.py exists, suggesting cli is imported from elsewhere or referenced indirectly.

## Facts
- tui_gateway/slash_worker.py line 113 calls cli.process_command(cmd)
- No tui_gateway/cli.py file exists
- No hermes_cli/cli.py file exists
- Search performed from /Users/davec/.hermes/hermes-agent

## Concepts
- command dispatch
- slash command handler
- cli.process_command

## Files
- `tui_gateway/slash_worker.py`

_Importance: 5 · Confidence: 1_
