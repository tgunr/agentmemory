---
type: Search
title: Found GatewayServices interface and billing overlay types in interfaces.ts
description: grep for "GatewayServices" with 15 lines of context in ui-tui interfaces.ts
resource: agentmemory://observation/obs_mvwize6o_13a117f2ead1
tags: ["GatewayServices", "React context provider props", "billing overlay state machine", "TUI parity", "GatewayRpc", "search"]
timestamp: 2026-10-31T14:57:44.589075+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

A targeted grep located the GatewayServices/GatewayProviderProps definitions and the billing overlay type block in ui-tui's app/interfaces.ts. The result confirms the billing overlay is a state machine mirroring legacy slash-command RPCs while sharing the CLI backend. This documents the TUI's gateway provider contract and billing screen/outcome types for later navigation.

## Facts
- GatewayServices interface (line 107) has two fields: gw: GatewayClient and rpc: GatewayRpc
- GatewayProviderProps (line 112) takes children: ReactNode and value: GatewayServices
- Billing overlay (Phase 2b: full-modal TUI parity): bare `/billing` no longer parses sub-commands; it fetches billing.state and opens the overlay
- Overlay is a state machine (overview to buy|autoreload|limit to confirm) performing the same RPCs as old slash flows: billing.charge, charge_status, auto_reload, step_up; backend unchanged and shared with the CLI
- BillingScreen type (line 124): 'autoreload' | 'buy' | 'confirm' | 'hermes' | 'limit' | 'overview' | 'stepup'
- BillingChargeOutcome type includes 'submitted' (202 accepted; settlement reported via transcript lines) and 'needs_remote_spending' (insufficient_scope, routes to stepup screen)
- Line 476 references gateway: GatewayServices inside another interface

## Concepts
- GatewayServices
- React context provider props
- billing overlay state machine
- TUI parity
- GatewayRpc

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/interfaces.ts`

_Importance: 2 · Confidence: 1_
