---
type: FileRead
title: Read fleet rendering logic in profile-switcher.tsx
description: Lines 462-516 of chat sidebar profile switcher component
resource: agentmemory://observation/obs_mtd6nay2_140d40244be5
tags: ["React component conditional rendering", "Fleet mode UI", "Profile switching", "プレイスイッチャー", "fileread"]
timestamp: 2026-08-28T16:45:23.110184+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Read the fleet/active gateway strip rendering section of profile-switcher.tsx. The code shows conditional rendering between fleet mode (mapping fleetSequence with FleetDivider and FleetRestGroup) and normal mode (activeStrip), including home profile pill and add profile button. This is part of the chat sidebar profile switching UI.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- File is 1359 lines total, 51812 bytes; read showed lines 462-516 (truncated)
- Component renders active gateway squares differently in fleet mode versus normal mode
- Fleet mode maps over fleetSequence, rendering FleetDivider for active entries and FleetRestGroup for rest entries
- ProfilePill with glyph "home" is rendered for defaultProfile when active
- AddProfileButton is rendered at the end of the strip
- Uses Fragment keyed "active" for active connection entries

## Concepts
- React component conditional rendering
- Fleet mode UI
- Profile switching
- プレイスイッチャー

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 4 · Confidence: 1_
