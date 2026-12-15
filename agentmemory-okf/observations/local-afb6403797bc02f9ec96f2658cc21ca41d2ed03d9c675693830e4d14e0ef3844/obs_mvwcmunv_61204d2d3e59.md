---
type: Search
title: Search for slash command implementations
description: Locating slash command registry and catalog logic
resource: agentmemory://observation/obs_mvwcmunv_61204d2d3e59
tags: ["slash commands", "nanostores", "RPC catalog loading", "state management", "search"]
timestamp: 2026-10-31T12:00:01.719714+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 5
confidence: 1
---
# Summary

The user searched for "SLASH_COMMANDS" to understand how slash commands are registered and managed in the UI. The search revealed that commands are registered in a registry file and the catalog is fetched from a gateway via RPC, synchronized with the session ID.

## Facts
- SLASH_COMMANDS are defined in ./app/slash/registry.ts
- app/slashCatalog.ts manages fetching and storing the slash command catalog via RPC
- The catalog is stored in a nanostores atom named $slashCatalog
- The catalog reloads automatically when 'skills.changed' events are received

## Concepts
- slash commands
- nanostores
- RPC catalog loading
- state management

## Files
- `app/slash/registry.ts`
- `app/slashCatalog.ts`

_Importance: 5 · Confidence: 1_
