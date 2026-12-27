---
type: Search
title: Search for ensureGatewayForAgent and SSH references across store modules
description: Exploring gateway activation and SSH transport call sites
resource: agentmemory://observation/obs_mtda3llp_aecb443265a9
tags: ["gateway activation", "SSH transport", "ensureGatewayForAgent", "search"]
timestamp: 2026-08-28T18:22:02.265316+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A grep search located the ensureGatewayForAgent definition and its call sites, confirming it lives in src/store/gateway.ts and is consumed by profile.ts and the gateway store itself. SSH appears as a transport kind in connection and profile logic.

## Facts
- ensureGatewayForAgent is defined in src/store/gateway.ts at line 1300
- src/store/profile.ts imports ensureGatewayForAgent and calls it around lines 690-691
- Gateway store also references it at lines 973 and 1741
- SSH transport is referenced across gateway.ts, connections.ts, profile.ts, session.ts, and other store modules

## Concepts
- gateway activation
- SSH transport
- ensureGatewayForAgent

## Files
- `src/store/gateway.ts`
- `src/store/profile.ts`

_Importance: 3 · Confidence: 1_
