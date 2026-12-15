---
type: FileRead
title: Read cli.py implementation
description: Examining process_command logic in the Hermes CLI
resource: agentmemory://observation/obs_mvwcmkx4_d0198645b49d
tags: ["slash command dispatch", "command resolution", "middleware pattern", "REPL command processing", "fileread"]
timestamp: 2026-10-31T11:59:49.093594+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

The user is inspecting the command dispatch loop within the CLI. This reveals how slash commands are parsed, resolved through a registry, and passed through various middleware layers like observability, gateway settings, and plugins before execution.

## Facts
- process_command handles slash commands via a dispatch mechanism.
- Command resolution uses hermes_cli.commands.resolve_command.
- Includes specific logic for /resume and /sessions to handle one-shot session selection (Issue #34584).
- Command flow: Resolve -> Metrics -> Gateway Settings -> Plugins/Observers -> Gateway Commands -> Local Handler.
- Unregistered slash commands follow a precedence: quick_commands, plugins, bundles, skills, and prefix expansion.

## Concepts
- slash command dispatch
- command resolution
- middleware pattern
- REPL command processing

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
