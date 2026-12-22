---
type: Search
title: Search for slash command references in CLI and gateway
description: grep over hermes-agent Python files found two slash-related matches
resource: agentmemory://observation/obs_mt4id0yp_9139235ebd05
tags: ["slash commands", "CLI tooling", "code search/grep", "search"]
timestamp: 2026-08-22T15:03:23.423679+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A terminal grep command searched multiple Python files in the hermes-agent project for references to "slash" commands. Two results were found: cli.py line 11607 documenting slash command behavior when the agent is busy, and gateway/run.py line 17899 commenting that quick commands are slash capabilities with type:exec. This helps trace how slash commands are handled across the CLI and gateway layers.

## Facts
- Searched hermes_cli/config.py, hermes_cli/config_defaults.py, cli.py, tui_gateway/methods_tools.py, gateway/run.py for slash patterns
- Match in cli.py line 11607: mentions slash command typed while agent is busy
- Match in gateway/run.py line 17899: comment notes quick commands are slash capabilities too with type:exec
- Command exit code 0, no errors, cwd /Users/davec/.hermes/hermes-agent

## Concepts
- slash commands
- CLI tooling
- code search/grep

## Files
- `cli.py`
- `gateway/run.py`

_Importance: 3 · Confidence: 1_
