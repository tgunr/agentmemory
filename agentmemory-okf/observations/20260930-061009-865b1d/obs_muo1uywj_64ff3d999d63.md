---
type: Search
title: Search profile.ts exports and ConnectionState in global.d.ts
description: Exploring profile store API surface and global type definitions
resource: agentmemory://observation/obs_muo1uywj_64ff3d999d63
tags: ["profile management", "atom state", "ConnectionState", "search"]
timestamp: 2026-09-30T11:56:32.752843+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The search confirmed no ConnectionState definition in global.d.ts. The profile store module exposes a rich set of atoms and functions for managing profiles, connections, and routing, with ALL_PROFILES as a sentinel value.

## Facts
- grep for "ConnectionState" in src/global.d.ts returned no matches
- src/store/profile.ts exports atoms: $activeProfile, $profiles, $profilesByConnection, $profileOrder, $profileColors, $activeGatewayProfile, $newChatProfile, $newChatRoute, $newChatConnectionId, $freshSessionRequest, $gatewaySwapTarget, $hydrationSyncProfile
- ALL_PROFILES constant equals '__all__' defined at line 928
- Key functions: normalizeProfileKey, profileLabel, setActiveProfile, refreshProfiles, resolveNewChatOwnerRoute, resolveActiveSourceOwnerRoute, prewarmProfileBackend, captureNewChatSource, pinLegacyNewChatProfile
- AgentProfileRoute type aliases SessionOwnerRoute

## Concepts
- profile management
- atom state
- ConnectionState

## Files
- `src/store/profile.ts`
- `src/global.d.ts`

_Importance: 3 · Confidence: 1_
