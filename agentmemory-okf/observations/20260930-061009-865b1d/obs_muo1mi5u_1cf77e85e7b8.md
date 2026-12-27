---
type: Search
title: Profile and connection switcher state lookups
description: Locating profile atoms and connection label usage in desktop app
resource: agentmemory://observation/obs_muo1mi5u_1cf77e85e7b8
tags: ["nanostores atoms", "profile scope normalization", "connection switcher", "search"]
timestamp: 2026-09-30T11:49:57.998250+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Searched profile.ts for active gateway profile and scope atoms, and connection-switcher.tsx for how connection labels are consumed. Found that profile scope derives from show-all flag plus active gateway, and the switcher renders connection.label throughout its UI.

## Facts
- $activeGatewayProfile is atom<string>('default') in src/store/profile.ts:298
- $newChatProfile is atom<string | null>(null) for next new chat profile picker
- ALL_PROFILES constant is '__all__' at src/store/profile.ts:928
- sidebarProfileForScope maps ALL_PROFILES to 'all', otherwise normalizes profile key
- $profileScope is computed from $showAllProfiles and $activeGatewayProfile
- connection-switcher.tsx imports $activeConnectionId, $connectionsRegistry, $pendingConnectionId, selectConnection from @/store/connections
- Switcher displays connection.label and uses it for error notifications and aria-labels

## Concepts
- nanostores atoms
- profile scope normalization
- connection switcher

## Files
- `src/store/profile.ts`
- `src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 3 · Confidence: 1_
