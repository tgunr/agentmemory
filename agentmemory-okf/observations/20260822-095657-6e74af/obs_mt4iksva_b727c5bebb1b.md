---
type: Search
title: Documentation search for quick commands and type definitions
description: Searched website/docs for quick_commands references and type: exec/alias/slash patterns
resource: agentmemory://observation/obs_mt4iksva_b727c5bebb1b
tags: ["quick commands", "type: exec", "type: alias", "slash commands", "search"]
timestamp: 2026-08-22T15:09:26.180359+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent documentation for quick command references and type definitions. Found that quick commands are documented across four markdown files, with type: exec and type: alias used in CLI, configuration, and slash command docs. A key constraint was discovered: string-only prompt shortcuts cannot be quick commands and must use skills or type: alias instead.

## Facts
- Four docs reference quick commands: website/docs/user-guide/tui.md, website/docs/user-guide/cli.md, website/docs/user-guide/configuration.md, website/docs/reference/slash-commands.md
- type: exec appears in cli.md lines 242, 245; configuration.md lines 2209, 2212, 2215, 2218; slash-commands.md lines 163, 166
- type: alias appears in cli.md line 248; configuration.md line 2221; slash-commands.md line 169
- slash-commands.md line 175 states: string-only prompt shortcuts are not supported as quick commands; longer reusable prompts should go in a skill, or use type: alias to point at an existing slash command

## Concepts
- quick commands
- type: exec
- type: alias
- slash commands

## Files
- `website/docs/user-guide/tui.md`
- `website/docs/user-guide/cli.md`
- `website/docs/user-guide/configuration.md`
- `website/docs/reference/slash-commands.md`

_Importance: 5 · Confidence: 1_
