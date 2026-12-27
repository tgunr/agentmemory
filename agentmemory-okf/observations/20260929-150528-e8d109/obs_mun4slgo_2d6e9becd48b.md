---
type: Search
title: Search for profile-related i18n keys in desktop types.ts
description: Grep for projectSwitcher, ProfilesI18n, profiles: in types.ts
resource: agentmemory://observation/obs_mun4slgo_2d6e9becd48b
tags: ["i18n types", "profile localization", "TypeScript type definitions", "search"]
timestamp: 2026-09-29T20:30:54.886210+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 3
confidence: 1
---
# Summary

A grep search in the desktop app's i18n types.ts file found 3 relevant matches for profile-related localization keys: a scopesRestored function type, a profiles namespace, and a body function type. These are likely used for internationalization of profile-related UI strings.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts
- Line 1307: scopesRestored: (profiles: string) => string
- Line 2628: profiles: {
- Line 3013: body: (profiles: string) => string
- Exit code 0, 3 matches found (limited by head -30)

## Concepts
- i18n types
- profile localization
- TypeScript type definitions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
