---
type: Search
title: Grep results for profile and project scope symbols
description: Searched store/profile.ts and store/projects.ts for profile key normalization, active profile atom, ALL_PROFILES constant, profileScope computed, and isNoProject usage
resource: agentmemory://observation/obs_munyzc9z_7481dcf7393b
tags: ["profile management", "reactive state atoms and computed values", "project filtering / isNoProject", "search"]
timestamp: 2026-09-30T10:35:58.052996+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 3
confidence: 1
---
# Summary

A grep search across store/profile.ts and store/projects.ts located the key symbols used for profile scoping and project filtering. These results reveal how the active gateway profile atom, ALL_PROFILES sentinel, and profileScope computed value work together, and where isNoProject is checked in project logic.

## Facts
- normalizeProfileKey is exported at store/profile.ts:40
- $activeGatewayProfile atom is defined at store/profile.ts:298
- ALL_PROFILES constant ('__all__') is at store/profile.ts:928
- $profileScope computed derives from $showAllProfiles and $activeGatewayProfile at store/profile.ts:951
- project.isNoProject is referenced at store/projects.ts:234

## Concepts
- profile management
- reactive state atoms and computed values
- project filtering / isNoProject

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
