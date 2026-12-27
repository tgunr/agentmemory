---
type: Search
title: ProfileInfo type definition and usage found
description: Grep results from desktop app store and types files
resource: agentmemory://observation/obs_muo1fgg0_d66cb042933d
tags: ["ProfileInfo interface", "Zustand atoms", "TypeScript type import", "search"]
timestamp: 2026-09-30T11:44:29.180892+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Searched for ProfileInfo references in the Hermes desktop app. Found the interface definition in src/types/hermes.ts and its consumption in src/store/profile.ts where two Zustand atoms track profiles. The projectSwitcher grep portion returned no visible matches in the output.

## Facts
- ProfileInfo interface defined in src/types/hermes.ts at line 1092
- ProfileInfo fields include display_name?, bot_title?, has_env, is_default, model: null | string
- src/store/profile.ts imports ProfileInfo and defines $profiles atom (line 62) and $profilesByConnection atom (line 68)
- profileLabel function at line 49 uses Pick<ProfileInfo, 'display_name' | 'name'>

## Concepts
- ProfileInfo interface
- Zustand atoms
- TypeScript type import

## Files
- `src/types/hermes.ts`
- `src/store/profile.ts`

_Importance: 5 · Confidence: 1_
