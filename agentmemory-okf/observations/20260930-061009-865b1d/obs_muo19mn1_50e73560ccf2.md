---
type: Search
title: Found connection and gateway state atom exports
description: Searched store files for reactive state definitions in Hermes desktop app
resource: agentmemory://observation/obs_muo19mn1_50e73560ccf2
tags: ["Zustand atoms", "HermesConnection state", "ConnectionState", "gateway connection management", "search"]
timestamp: 2026-09-30T11:39:57.274605+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Searched the Hermes desktop app store files to locate key reactive state atoms and functions related to connections and gateways. Found $connection and $gatewayState atoms in session.ts, activeGatewayConnectionId function in gateway.ts, and a $gateway export also in gateway.ts. These define the core connection state management for the application.

## Facts
- src/store/gateway.ts:611 exports activeGatewayConnectionId() returning null | string
- src/store/session.ts:951 exports $connection atom of type HermesConnection | null, initialized to null
- src/store/session.ts:952 exports $gatewayState atom of type ConnectionState, initialized to 'idle'
- src/store/gateway.ts:326 exports $gateway referencing g.$gateway

## Concepts
- Zustand atoms
- HermesConnection state
- ConnectionState
- gateway connection management

## Files
- `src/store/session.ts`
- `src/store/gateway.ts`

_Importance: 5 · Confidence: 1_
