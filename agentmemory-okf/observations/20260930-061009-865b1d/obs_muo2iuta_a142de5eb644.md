---
type: CommandRun
title: Inspect profile and connection store exports
description: Read exported profile store API and a connection store snippet
resource: agentmemory://observation/obs_muo2iuta_a142de5eb644
tags: ["profile store", "connection store", "Nano Stores atoms", "computed state", "commandrun"]
timestamp: 2026-09-30T12:15:07.386864+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The command inspected the desktop app's profile store exports and a portion of the connection store. It confirmed the profile store exposes profile, ordering, color, gateway, new-chat, hydration, and prewarm-related state and helpers, while the connection store tracks pending connection state and derives an active connection profile object.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- profile.ts exports at least 30 symbols, including normalizeProfileKey, profileLabel, $activeProfile, $profiles, $profilesByConnection, setActiveProfile, refreshProfiles, $profileOrder, $profileColors, $activeGatewayProfile, $newChatProfile, AgentProfileRoute, $newChatRoute, $newChatConnectionId, captureNewChatSource, resolveNewChatOwnerRoute, resolveActiveSourceOwnerRoute, $freshSessionRequest, $gatewaySwapTarget, $hydrationSyncProfile, prewarmProfileBackend, EnsureGatewayAgentOptions, and ALL_PROFILES
- connections.ts declares $pendingConnectionId as atom<null | string>(null)
- connections.ts defines $activeConnectionProfile as a computed value over $activeConnectionId, $activeGatewayProfile, and $connection
- The computed includes connectionId, descriptorProfile from connection?.profile, profile from the active gateway profile, and registryScoped from connection?.registryScoped

## Concepts
- profile store
- connection store
- Nano Stores atoms
- computed state

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 3 · Confidence: 1_
