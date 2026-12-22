---
type: FileRead
title: Read profile-switcher.tsx sidebar profile dropdown and pill components
description: Lines 820 onward of the desktop chat sidebar profile switcher implementation
resource: agentmemory://observation/obs_mtd5oy51_be9b7a379d8e
tags: ["React TSX components", "dropdown menu", "hover prewarming", "profile switcher", "fleet rail", "accessibility attributes", "connection status indicators", "fileread"]
timestamp: 2026-08-28T16:18:40.211092+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 2
confidence: 1
---
# Summary

The read inspected the lower half of the desktop sidebar profile switcher, covering dropdown rows, profile pill buttons, and fleet rail dividers. These components handle profile selection, hover-intent prewarming, connection-related visuals, and accessibility attributes. The chunk was truncated, so details after the FleetDivider render were not captured.

## Facts
- Read a 130-line chunk starting at line 820 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx; output ended mid-FleetDivider.
- ProfileDropdownItem is a per-profile dropdown row component accepting color, label, and name and using useProfilePrewarm(name), calling startPrewarm on pointer enter and cancelPrewarm on pointer leave.
- It renders a DropdownMenuRadioItem with value set to name, a ProfileGlyph, and a truncated label.
- ProfilePill accepts active, connectionId, glyph, label, muted, pending, and slot; it wraps a ghost icon-xs Button in a Tip and exposes aria-busy, aria-label, aria-pressed, data-connection-id, and data-slot.
- ProfilePill shows a spinning Loader2 when pending and otherwise a Codicon glyph; active and muted states adjust background, text color, and opacity.
- FleetDivider is the gateway marker for fleet rail groups; it returns null without a connection, resolves connectionId from connectionId or id, renders ConnectionGlyph, shows reachability data, and uses data-slot profile-rail-divider; the first group omits the hairline.
- Comments describe an amber dot when the roster last found a fleet gateway unreachable.

## Concepts
- React TSX components
- dropdown menu
- hover prewarming
- profile switcher
- fleet rail
- accessibility attributes
- connection status indicators

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 2 · Confidence: 1_
