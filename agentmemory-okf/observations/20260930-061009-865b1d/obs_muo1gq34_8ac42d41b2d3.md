---
type: FileRead
title: Read profile.ts store file (partial)
description: Hermes desktop app store layer, lines 1-60 of 1188
resource: agentmemory://observation/obs_muo1gq34_8ac42d41b2d3
tags: ["nanostores", "profile state management", "canonical profile key normalization", "Hermes desktop app", "fileread"]
timestamp: 2026-09-30T11:45:28.333639+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the first 60 lines of a 1188-line TypeScript store file managing profile state in the Hermes desktop app. The excerpt establishes canonical profile key normalization ('default' fallback), presentation-only labels, and an active profile atom sourced from the local backend. This is core identity/routing state used across the store layer for gateway and session management.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts
- File size: 50617 bytes, total lines: 1188, truncated after line 60
- Defines normalizeProfileKey() which returns 'default' for empty/null/undefined trimmed profile names
- Defines profileLabel() using display_name fallback to canonical name (presentation only)
- Exports $activeProfile nanostores atom initialized to 'default', mirroring /api/profiles/active current
- Uses nanostores atom, batch, computed; imports from @hermes/shared, @hermes/hermes, @/lib/storage, @/store/*

## Concepts
- nanostores
- profile state management
- canonical profile key normalization
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 5 · Confidence: 1_
