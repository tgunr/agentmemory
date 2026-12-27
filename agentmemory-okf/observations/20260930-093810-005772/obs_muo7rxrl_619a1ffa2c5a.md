---
type: FileRead
title: Read statusbar-prefs.ts status bar preference store
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/statusbar-prefs.ts
resource: agentmemory://observation/obs_muo7rxrl_619a1ffa2c5a
tags: ["persistent atom", "local storage migration", "status bar visibility", "zustand store", "fileread"]
timestamp: 2026-09-30T14:42:09.196673+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

Read the status bar preferences store, which implements a v2 migration path for legacy status bar visibility and hidden-item storage keys. The module exposes atoms for whole-bar visibility and per-item hidden state, with sanitization codecs to preserve empty arrays and a legacy seed function that strips the auto-seeded approval-mode id.

## Facts
- Imports Codecs, persistentAtom from '@/lib/persisted', readKey from '@/lib/storage', and modeBound from '@/store/interface-mode'
- Uses v2 storage keys hermes.desktop.statusbarHidden.v2 and hermes.desktop.statusbarVisible.v2, deliberately not seeding from legacy v1 keys
- $statusbarVisiblePref is a persistentAtom defaulting to true; $statusbarVisible is modeBound to it with toggleStatusbarVisible()
- STATUSBAR_HIDDEN_BY_DEFAULT lists 10 item IDs: agents, cache-hit-rate, context-usage, cron, running-timer, session-timer, system-resources, terminal, tokens-per-second, webhooks
- legacyHiddenSeed() reads LEGACY_HIDDEN_STORAGE_KEY, removes 'approval-mode', and falls back to defaults on missing or invalid data
- $statusbarHiddenIds uses Codecs.json with sanitizeHiddenIds so empty arrays persist instead of being dropped
- setStatusbarItemVisible(id, visible) toggles membership in the hidden set; output truncated at line 85

## Concepts
- persistent atom
- local storage migration
- status bar visibility
- zustand store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/statusbar-prefs.ts`

_Importance: 5 · Confidence: 1_
