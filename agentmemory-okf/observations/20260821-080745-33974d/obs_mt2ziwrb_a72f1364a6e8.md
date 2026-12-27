---
type: CommandRun
title: Inspected setCatalog and skills slash command in ops.ts
description: Terminal sed read of the TUI command implementation around lines 470-510
resource: agentmemory://observation/obs_mt2ziwrb_a72f1364a6e8
tags: ["TypeScript TUI slash commands", "RPC commands.catalog", "skill catalog state", "slash.exec gateway request", "commandrun"]
timestamp: 2026-08-21T13:28:19.027219+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 2
confidence: 1
---
# Summary

The terminal command inspected a section of the UI TUI slash command source file. It revealed how command catalog data is loaded into local state and how the skills command dispatches subcommands or executes through the slash worker.

## Facts
- Command ran sed -n '470,510p' on ~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts and exited 0 with no error.
- The output shows a commands.catalog RPC handler that calls ctx.local.setCatalog with canon, categories, pairs, skillCount from catalog.skill_count, and sub.
- The skills slash command handles browse, inspect, and install actions and opens a skillsHub overlay when no argument is provided.
- For a skills subcommand, it parses the first token as sub and remaining text as query, then can call gateway.gw.request with slash.exec using command cmd.slice(1) and session_id ctx.sid.

## Concepts
- TypeScript TUI slash commands
- RPC commands.catalog
- skill catalog state
- slash.exec gateway request

## Files
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`

_Importance: 2 · Confidence: 1_
