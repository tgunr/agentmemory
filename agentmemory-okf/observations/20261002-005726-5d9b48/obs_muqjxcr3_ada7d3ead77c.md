---
type: Search
title: Profile keybinding definitions in actions.ts
description: Search for "profile" in desktop keybind actions.ts returned 88 matches, truncated at a lower bound.
resource: agentmemory://observation/obs_muqjxcr3_ada7d3ead77c
tags: ["keybinding architecture", "profile switching", "tab slot shortcuts", "action registry and categories", "search"]
timestamp: 2026-10-02T05:57:49.644346+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 3
confidence: 1
---
# Summary

The search exposed how the desktop keybinding system organizes profile switching alongside tab and session slot actions. Profile slots reuse mod+1 through mod+9 chords, while tab-slot actions use the same chords but pass through when no eligible tab strip exists. This matters for understanding rebinding semantics because profile and tab actions are separate actions even when they share chords.

## Facts
- actions.ts defines KeybindCategory as composer, profiles, session, navigation, and view; profiles is a rebindable category while composer is read-only.
- PROFILE_SLOT_COUNT is 18, covering named profiles with mod+1 through mod+9 and mod+alt+1 through mod+alt+9 for slots 10-18.
- PROFILE_SWITCH_ACTIONS generates ids profile.switch.1 through profile.switch.18 with default combos from comboForSlot; the default profile uses a separate ⌘D mnemonic per profile.default.
- TAB_SLOT_COUNT is 9 and SESSION_SLOT_COUNT is 9, both mirroring positional slot numbering.
- The search matched 88 lines and was truncated, so total_count is a lower bound; offset=50 or a narrower pattern can reveal more.

## Concepts
- keybinding architecture
- profile switching
- tab slot shortcuts
- action registry and categories

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/keybinds/actions.ts`

_Importance: 3 · Confidence: 1_
