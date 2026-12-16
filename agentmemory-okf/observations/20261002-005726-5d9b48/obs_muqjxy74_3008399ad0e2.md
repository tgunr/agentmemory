---
type: Search
title: Search for profile switch patterns
description: Searching use-keybinds.ts for profile navigation logic
resource: agentmemory://observation/obs_muqjxy74_3008399ad0e2
tags: ["keybinding handlers", "slot-based navigation", "command pattern", "fallback mechanism", "search"]
timestamp: 2026-10-02T05:58:17.437413+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The search identifies how profile switching is handled via keybindings in the desktop application. It specifically maps slot-based profile switches and demonstrates the fallback mechanism between tab slots and profile slots.

## Facts
- Found 81 matches for the pattern "profile\.switch|profile\.next"
- In use-keybinds.ts, profile.switch.{slot} handlers are mapped to switchProfileToSlot(slot)
- Keybinds are implemented via a loop iterating up to PROFILE_SLOT_COUNT
- view.tabSlot.N keybinds fall through to profile.switch.N if no tab strip is eligible

## Concepts
- keybinding handlers
- slot-based navigation
- command pattern
- fallback mechanism

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/hooks/use-keybinds.ts`

_Importance: 5 · Confidence: 1_
