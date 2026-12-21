---
type: CommandRun
title: Inspected desktop statusbar item definitions
description: Read lines 470-530 of use-statusbar-items.tsx in the desktop app
resource: agentmemory://observation/obs_muo0fo0o_dd570d2a12ef
tags: ["React useMemo", "StatusbarItem", "lockedVisible", "desktop shell statusbar", "commandrun"]
timestamp: 2026-09-30T11:16:39.382340+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The terminal command inspected the desktop app's statusbar item construction to understand left-side controls and their visibility behavior. The code shows locked statusbar entries for command center, gateway switching, profile switching, project switching, and gateway health, with several conditional hidden states.

## Facts
- Command ran from ~/.hermes/hermes-agent/apps/desktop and printed lines 470-530 of src/app/shell/hooks/use-statusbar-items.tsx.
- The snippet defines coreLeftStatusbarItems as a useMemo containing readonly StatusbarItem entries.
- command-center is an action item with a Command icon, lockedVisible true, and opens or toggles the command center.
- gateway-switcher is conditionally hidden unless sessionsShowing and lockedVisible, rendering StatusbarGatewaySwitcher.
- profile-switcher is hidden unless sessionsShowing and not profileRailVisible, rendering a compact ProfileSwitcher.
- project-switcher is lockedVisible and renders a compact ProjectSwitcher for selecting a project or All projects.
- gateway-health shows a gateway label and detail, hides when botsShowing, and uses Activity, AlertCircle, or GlyphSpinner based on inferenceReady and gatewayRestarting.

## Concepts
- React useMemo
- StatusbarItem
- lockedVisible
- desktop shell statusbar

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
