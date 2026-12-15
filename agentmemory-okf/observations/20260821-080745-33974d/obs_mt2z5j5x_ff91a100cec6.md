---
type: Search
title: Search for slash command definitions
description: Investigating the implementation of the chat menu slash commands
resource: agentmemory://observation/obs_mt2z5j5x_ff91a100cec6
tags: ["slash commands", "TUI routing", "single source of truth", "search"]
timestamp: 2026-08-21T13:17:54.880374+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The user performed a grep search across the ui-tui source directory to locate where slash commands are defined. The results suggest that command-specific logic is encapsulated in the /app/slash/commands/ directory.

## Facts
- The search results point to /app/slash/commands/ as a likely location for command logic.
- Files like subscription.ts and topup.ts contain comments indicating they are "single source of truth" for rendering and routing.
- The file /app/slash/commands/subscription.ts is explicitly mentioned in relation to the overlay rendering and routing keys.

## Concepts
- slash commands
- TUI routing
- single source of truth

## Files
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/subscription.ts`
- `~/.hermes/hermes-agent/ui-tui/src/app/slash/commands/topup.ts`
- `~/.hermes/hermes-agent/ui-tui/src/types/hermes-ink.d.ts`

_Importance: 4 · Confidence: 1_
