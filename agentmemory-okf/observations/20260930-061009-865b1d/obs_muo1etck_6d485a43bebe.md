---
type: Search
title: Gateway store atom definitions and active gateway functions
description: grep results from src/store/gateway.ts in Hermes desktop app
resource: agentmemory://observation/obs_muo1etck_6d485a43bebe
tags: ["gateway registry", "atom state management", "HMR singleton pattern", "active gateway selection", "プロファイルベースルーティング", "search"]
timestamp: 2026-09-30T11:43:59.249937+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Searched gateway.ts for GatewayHandle type definitions and active gateway accessor functions. Found atom state ($gateway, $activeProfile), the HMR singleton preservation pattern, and the activeGateway()/activeGatewayConnectionId() resolution logic that distinguishes primary profile from named scopes. This reveals how the gateway registry routes sessions and avoids split-brain between activeKey and the profile atom.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts
- Line 280: $gateway atom typed as HermesGateway | null, initialized to null
- Line 287: $activeProfile atom typed as string, initialized to 'default'
- Lines 291-306: Dev-only HMR pattern stores singletons on globalThis keyed by STATE_KEY to preserve live sockets across UI edits; prod uses module-local singleton
- Lines 337-339: activeGatewayProfileKey() returns g.$activeProfile.get()
- Lines 341-343: configureGatewayRegistry(cfg: RegistryConfig) assigns g.config
- Lines 560-563: activeGateway() returns g.primaryGateway when activeKey equals g.primaryProfile, otherwise resolves named scope socket
- Lines 611-613: activeGatewayConnectionId() returns primary connection id or config callback result when on primary profile

## Concepts
- gateway registry
- atom state management
- HMR singleton pattern
- active gateway selection
- プロファイルベースルーティング

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`

_Importance: 4 · Confidence: 1_
