---
type: FileRead
title: Read profile.ts state management file
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts
resource: agentmemory://observation/obs_muo0kjoe_58e9c404f150
tags: ["nanostores state management", "profile state management", "Hermes desktop store", "fileread"]
timestamp: 2026-09-30T11:20:27.034450+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the profile store file which manages profile state for the Hermes desktop app. It defines canonical profile key normalization, profile labeling for display, and nanostores atoms for active profile, profile list, and per-connection profile caching.

## Facts
- File defines profile state using nanostores atoms: $activeProfile, $profiles, $profilesByConnection
- normalizeProfileKey() trims profile names, defaults empty to "default"
- profileLabel() returns display_name if set, else canonical name; label is presentation-only
- setActiveProfile() sets $activeProfile atom
- Imports from @hermes/shared, @/hermes, @/lib/storage, @/store/gateway, and other store modules

## Concepts
- nanostores state management
- profile state management
- Hermes desktop store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 4 · Confidence: 1_
