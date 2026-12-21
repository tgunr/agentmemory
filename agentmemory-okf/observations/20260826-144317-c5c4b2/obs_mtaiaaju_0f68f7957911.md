---
type: Search
title: Searched codebase for slash command registration and routing patterns
description: Searched /Users/davec/.hermes/hermes-agent for slash command related code
resource: agentmemory://observation/obs_mtaiaaju_0f68f7957911
tags: ["slash command registration", "command routing", "CLI/TUI integration", "search"]
timestamp: 2026-08-26T19:47:52.935951+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 5
confidence: 1
---
# Summary

A file search was run across the Hermes agent codebase to locate all code related to slash command registration, detection, and routing. The search identified the central command registry in cli.py, a dedicated slash worker in tui_gateway, blueprint command generation in cron/blueprint_catalog.py, and various slash command entry points across the codebase. This establishes where slash commands are defined, detected, and dispatched in the system.

## Facts
- Search pattern matched slash.?command, custom.?command, user.?command, registerCommand, commands.directory, commandsDir, loadCommand
- Found 40 matches across files including cli.py, tui_gateway/slash_worker.py, cron/blueprint_catalog.py, tui_gateway/methods_tools.py, cron/scheduler.py, run_agent.py, hermes_state_search.py
- cli.py contains _looks_like_slash_command() at line 4791 and slash command handling around lines 11762-11969
- tui_gateway/slash_worker.py is a persistent slash-command worker with one HermesCLI per TUI session
- cron/blueprint_catalog.py defines blueprint_slash_command() at line 602
- CONTRIBUTING.md documents commands.py as the central slash command registry (CommandDef)

## Concepts
- slash command registration
- command routing
- CLI/TUI integration

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `/Users/davec/.hermes/hermes-agent/cron/blueprint_catalog.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
