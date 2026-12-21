---
type: CommandRun
title: Read desktop profile store and type definitions
description: Inspected profile normalization, active/profile caches, and ProfileInfo/overlay types
resource: agentmemory://observation/obs_mvuhanja_a85a82322bf3
tags: ["profile normalization", "profile registry caching", "ProfileInfo schema", "desktop profile export overlay", "Electron main process preferences", "commandrun"]
timestamp: 2026-10-30T04:34:58.340336+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 3
confidence: 1
---
# Summary

A terminal command read two source regions in the desktop app to document profile handling. It confirmed canonical profile key normalization, presentation-only labels, active profile atom semantics, and per-connection profile caching. It also exposed ProfileInfo and optional ProfileDesktopOverlay shapes used by profile exports.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src and printed lines 30-75 of store/profile.ts plus lines 1148-1175 of types/hermes.ts; exit code 0 with no error.
- store/profile.ts defines normalizeProfileKey(name: string | null | undefined): it trims the name and maps empty/null/undefined to "default"; this is the canonical key for comparing a session's owning profile against the live gateway profile.
- profileLabel(profile) returns the trimmed display_name from profile.yaml when set, otherwise profile.name; it is presentation-only and never used for comparison or routing.
- $activeProfile is an atom initialized to "default" and mirrors /api/profiles/active current; "default" is the root ~/.hermes. It is the statusbar display source of truth, while the desktop's stored preference may be unset and lives in the Electron main process.
- $profiles is a cached ProfileInfo[] initialized to NO_PROFILES, and $profilesByConnection is a map from connection to ProfileInfo[]; successful lists are cached per source so a re-home repaints from cache and a failed incoming read cannot borrow the outgoing source's profiles or blank a known source.
- types/hermes.ts defines ProfileInfo with optional display_name and bot_title, required has_env, is_default, model, name, path, provider, and skill_count; model and provider are nullable strings.
- types/hermes.ts also defines ProfileSetupCommand with a string command and the start of ProfileDesktopOverlay, an optional desktop appearance/interface overlay bundled into a profile export as desktop.json; it includes optional version, skin, and light/dark/system preference fields, and older or non-desktop exports may omit it.

## Concepts
- profile normalization
- profile registry caching
- ProfileInfo schema
- desktop profile export overlay
- Electron main process preferences

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts`

_Importance: 3 · Confidence: 1_
