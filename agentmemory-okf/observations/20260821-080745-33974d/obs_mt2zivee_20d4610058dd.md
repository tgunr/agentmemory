---
type: Search
title: Search for setCatalog and SlashCatalog handling in Hermes TUI
description: Grep across ~/.hermes/hermes-agent/ to trace catalog state wiring and gateway-side catalog construction
resource: agentmemory://observation/obs_mt2zivee_20d4610058dd
tags: ["SlashCatalog", "slash command registry", "gateway RPC catalog sync", "React useState pattern", "TUI app state management", "search"]
timestamp: 2026-08-21T13:28:17.261227+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 2
confidence: 1
---
# Summary

A grep was run to find where setCatalog is invoked and where the catalog is built on the gateway side, likely to understand how slash commands/widget apps get registered into the TUI catalog. Results show catalog state lives in useMainApp.ts and is populated from a gateway RPC in createGatewayEventHandler.ts, with a local fallback path in ops.ts. The gateway-side catalog builder search returned no hits in hermes_gateway/, suggesting catalog construction happens elsewhere or in the client.

## Facts
- setCatalog is a React state setter typed StateSetter<null | SlashCatalog>, initialized in ui-tui/src/app/useMainApp.ts:197 as const [catalog, setCatalog] = useState<null | SlashCatalog>(null)
- createGatewayEventHandler.ts:675 calls setCatalog with data from a gateway RPC; line 687 has a .catch that pushes activity "command catalog unavailable: ${rpcErrorMessage(e)}"
- slash/commands/ops.ts:477 calls ctx.local.setCatalog for local catalog updates; slash/commands/debug.ts:14 comments "The registry IS the catalog: every registered widget app becomes a slash..."
- interfaces.ts:483 and :523 both declare setCatalog: StateSetter<null | SlashCatalog> in context/session shapes
- Separate model catalog exists in hermes_cli/model_catalog.py (get_default_model_from_cache, get_curated_openrouter_models) — unrelated to slash-command catalog

## Concepts
- SlashCatalog
- slash command registry
- gateway RPC catalog sync
- React useState pattern
- TUI app state management

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/useMainApp.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/createGatewayEventHandler.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/ops.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/slash/commands/debug.ts`
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/interfaces.ts`

_Importance: 2 · Confidence: 1_
