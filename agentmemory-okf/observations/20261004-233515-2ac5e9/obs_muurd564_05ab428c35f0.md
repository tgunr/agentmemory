---
type: CommandRun
title: Memory Graph documentation and source code hits located
description: Searched website/docs and hermes_cli for memory graph references
resource: agentmemory://observation/obs_muurd564_05ab428c35f0
tags: ["Memory Graph", "Star Map", "journey command", "learning journey", "commandrun"]
timestamp: 2026-10-05T04:37:08.328377+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

Searched the Hermes repository documentation and Python source for memory graph references. Found consistent documentation across user guide, feature docs, and command references, plus implementation in hermes_cli/subcommands/journey.py and registration in main.py and commands.py. The Memory Graph / Star Map is a visual timeline of learned skills and memories available in desktop, TUI, and CLI contexts.

## Facts
- Docs hits found in website/docs/user-guide/desktop.md lines 173 and 276 describing Memory Graph / Star Map
- Docs hits in website/docs/user-guide/features/memory.md lines 250-252 covering CLI, TUI, and desktop app variants
- Reference docs hits in slash-commands.md line 73, profile-commands.md line 501, cli-commands.md line 93
- Source hits in hermes_cli/subcommands/journey.py lines 11-13 defining the journey command with aliases learning, memory-graph
- Source hits in hermes_cli/main.py line 2892 and hermes_cli/commands.py lines 135, 440
- Memory Graph is an interactive zoomable node graph of skills and memories with timeline, filterable by All / Used / Learned
- Share control exports map layout as compact code; layout only, no memory or skill text included
- CLI command hermes journey supports flags --play, --fps, --width, --height, --no-color, --json

## Concepts
- Memory Graph
- Star Map
- journey command
- learning journey

## Files
- `website/docs/user-guide/desktop.md`
- `website/docs/user-guide/features/memory.md`
- `website/docs/reference/slash-commands.md`
- `website/docs/reference/profile-commands.md`
- `website/docs/reference/cli-commands.md`
- `hermes_cli/subcommands/journey.py`
- `hermes_cli/main.py`
- `hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
