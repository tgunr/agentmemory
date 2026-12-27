---
type: Search
title: Search profiles.list usages and profile store exports
description: Ran grep in /Users/davec/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_mvuh6img_05805bbc56eb
tags: ["profiles.list", "profile store", "Zustand atoms", "Bot Mode roster", "profile switching", "search"]
timestamp: 2026-10-30T04:31:45.349312+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Searched for all profiles.list / profiles_list references across TypeScript sources and listed exports from store/profile.ts. The results show profiles.list is central to Bot Mode roster data in plugins/hermes-bots/data.ts and session-sweep.ts, while store/profile.ts is the main profile state module managing active profile, profile lists by connection, ordering, colors, and new-chat intents.

## Facts
- Command: grep -rn "profiles.list\|profiles_list" --include=*.ts --include=*.tsx . | head -20 followed by grep -n "export" store/profile.ts | head -40
- profiles.list references found in app/capabilities/scope-selector.tsx:85, app/capabilities/index.test.tsx:393, app/contrib/hooks/use-desktop-metrics.ts:230, plugins/hermes-bots/session-sweep.ts:278/317, plugins/hermes-bots/data.ts at lines 39/345/346/454/696/701/723/771/813/814/904/964/966/993/1059
- store/profile.ts exports atoms: $activeProfile, $profiles, $profilesByConnection, $profileOrder, $profileColors, $activeGatewayProfile, $newChatProfile, $newChatRoute, $newChatConnectionId
- store/profile.ts exports functions: normalizeProfileKey, profileLabel, setActiveProfile, invalidateProfileListFetches, refreshProfiles, setProfileOrder, sortByProfileOrder, setProfileColor, refreshActiveProfile, switchProfile, currentNewChatIntent, captureNewChatSource, pinLegacyNewChatProfile, isLegacyNewChatProfile
- store/profile.ts exports type AgentProfileRoute = SessionOwnerRoute

## Concepts
- profiles.list
- profile store
- Zustand atoms
- Bot Mode roster
- profile switching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/capabilities/scope-selector.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/capabilities/index.test.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-desktop-metrics.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/session-sweep.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hermes-bots/data.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 4 · Confidence: 1_
