---
type: CommandRun
title: Inspecting gateway-events.ts imports and exports
description: Verified re-export chain from gateway-contract.generated.js in shared module
resource: agentmemory://observation/obs_mu9ij5yd_75a1c8d79462
tags: ["TypeScript barrel exports", "gateway event type composition", "re-export pattern", "commandrun"]
timestamp: 2026-09-20T07:46:43.041333+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the top of gateway-events.ts to confirm its import/export structure. The file acts as a barrel that imports BackendGatewayEventMap from the generated contract module, re-exports everything from it, then adds client-local event types and composes them into a unified GatewayEventMap and GatewayEventName type.

## Facts
- File inspected: ~/.hermes/hermes-agent/apps/shared/src/gateway-events.ts
- Line 15: imports type BackendGatewayEventMap from './gateway-contract.generated.js'
- Line 17: re-exports all exports from './gateway-contract.generated.js'
- Line 23: defines ClientLocalGatewayEventMap interface
- Line 31: GatewayEventMap interface extends BackendGatewayEventMap and ClientLocalGatewayEventMap
- Line 33: GatewayEventName type is keyof GatewayEventMap
- Line 36: GatewayEvent generic interface is exported

## Concepts
- TypeScript barrel exports
- gateway event type composition
- re-export pattern

## Files
- `~/.hermes/hermes-agent/apps/shared/src/gateway-events.ts`

_Importance: 5 · Confidence: 1_
