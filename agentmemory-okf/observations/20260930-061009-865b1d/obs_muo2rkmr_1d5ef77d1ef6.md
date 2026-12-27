---
type: CommandRun
title: Found ConnectionState type definition in shared code
description: grep search in apps/shared/src for ConnectionState export
resource: agentmemory://observation/obs_muo2rkmr_1d5ef77d1ef6
tags: ["TypeScript union types", "Connection state machine", "WebSocket connection lifecycle", "JSON-RPC gateway", "commandrun"]
timestamp: 2026-09-30T12:21:54.097224+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

A terminal grep command located the ConnectionState type definition in the Hermes agent's shared package. The type is a union of five string literals representing WebSocket connection lifecycle states. This is part of the JSON-RPC gateway module in apps/shared/src/json-rpc-gateway.ts.

## Facts
- ConnectionState type is defined at apps/shared/src/json-rpc-gateway.ts line 14
- Type definition: export type ConnectionState = 'idle' | 'connecting' | 'open' | 'closed' | 'error'
- WebSocketLike type is defined on line 16 of the same file
- Command exit code was 0 (success)

## Concepts
- TypeScript union types
- Connection state machine
- WebSocket connection lifecycle
- JSON-RPC gateway

## Files
- `apps/shared/src/json-rpc-gateway.ts`

_Importance: 4 · Confidence: 1_
