---
type: CommandRun
title: Inspected journey CLI subcommand and grep journey references
description: Ran sed on hermes_cli/subcommands/journey.py and grep -rIln journey across agent/, hermes_cli/, tools/
resource: agentmemory://observation/obs_muurdng3_87f4609c75d4
tags: ["CLI subcommand parser", "journey / memory graph", "terminal UI timeline", "commandrun"]
timestamp: 2026-10-05T04:37:32.015094+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

The command inspected the journey subcommand parser and searched the codebase for journey references. It confirmed the "hermes journey" CLI subcommand mirrors the desktop Star Map / Memory Graph and TUI /journey overlay, with journey logic spread across CLI wiring, web routers, agent learning modules, and skill usage tools.

## Facts
- hermes_cli/subcommands/journey.py defines build_journey_parser(subparsers) adding a "journey" subcommand with aliases ["learning", "memory-graph"]
- The journey subcommand renders a terminal timeline bar chart of learned skills and memories over time (oldest at top, newest at bottom) plus a playable constellation scrubber
- It lazily imports register_cli from hermes_cli.journey and logs a debug message if wiring fails
- grep found "journey" references in 9 files: agent/learning_mutations.py, agent/learning_graph.py, hermes_cli/web_routers/status.py, hermes_cli/subcommands/journey.py, hermes_cli/cli_commands_mixin.py, hermes_cli/journey.py, hermes_cli/main.py, hermes_cli/commands.py, tools/skill_usage.py

## Concepts
- CLI subcommand parser
- journey / memory graph
- terminal UI timeline

## Files
- `hermes_cli/subcommands/journey.py`
- `agent/learning_mutations.py`
- `agent/learning_graph.py`
- `hermes_cli/web_routers/status.py`
- `hermes_cli/cli_commands_mixin.py`
- `hermes_cli/journey.py`
- `hermes_cli/main.py`
- `hermes_cli/commands.py`
- `tools/skill_usage.py`

_Importance: 5 · Confidence: 1_
