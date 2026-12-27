---
type: CommandRun
title: ConnectionState type definition located in shared package
description: Searched desktop store and shared package for ConnectionState and $connection references
resource: agentmemory://observation/obs_muo127vx_13ec6e22daa7
tags: ["TypeScript union type", "connection state machine", "shared package re-export", "commandrun"]
timestamp: 2026-09-30T11:34:11.562497+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Searched for ConnectionState usage and $connection variable across the desktop app and shared package. Found that ConnectionState is a TypeScript union type with five string literal values defined in the shared JSON-RPC gateway module and re-exported through the package index. The $connection variable was not found in session.ts.

## Facts
- Command executed from ~/.hermes/hermes-agent/apps/desktop
- ConnectionState is a union type, not an interface, defined at ../shared/src/json-rpc-gateway.ts line 14
- ConnectionState = 'idle' | 'connecting' | 'open' | 'closed' | 'error'
- ConnectionState is re-exported from ../shared/src/index.ts line 95
- No matches found for $connection in src/store/session.ts
- WebSocketLike type and GatewayClientOptions interface also defined in json-rpc-gateway.ts

## Concepts
- TypeScript union type
- connection state machine
- shared package re-export

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `~/.hermes/hermes-agent/apps/desktop/../shared/src/json-rpc-gateway.ts`
- `~/.hermes/hermes-agent/apps/desktop/../shared/src/index.ts`

_Importance: 5 · Confidence: 1_
