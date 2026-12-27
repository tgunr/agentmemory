---
type: CommandRun
title: Read appLayout.tsx component definitions lines 460-560
description: terminal sed output from ~/.hermes/hermes-agent/ui-tui/src/components/appLayout.tsx
resource: agentmemory://observation/obs_mu9icy0w_19b5ddb596ec
tags: ["React memo", "Zustand stores", "terminal user interface (TUI)", "AlternateScreen / inline mode", "commandrun"]
timestamp: 2026-09-20T07:41:52.828621+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Read lines 460-560 of appLayout.tsx to inspect the overlay panes and AppLayout shell structure. The code shows memoized React components for agents, journey, and status rule overlays, plus conditional alternate screen vs inline mode rendering for the terminal TUI.

## Facts
- File path: ~/.hermes/hermes-agent/ui-tui/src/components/appLayout.tsx
- Lines 460-560 define AgentsOverlayPane, JourneyPane, StatusRulePane, and the start of AppLayout
- AgentsOverlayPane renders AgentsOverlay inside PerfPane when overlay.agents is true
- JourneyPane renders Journey inside PerfPane when overlay.journey is true
- StatusRulePane conditionally returns null unless ui.statusBar matches the 'at' prop ('top' or 'bottom')
- AppLayout uses INLINE_MODE to choose between Fragment and AlternateScreen shell components
- Components consume Zustand stores $uiState and $overlayState via useStore and useGateway hook

## Concepts
- React memo
- Zustand stores
- terminal user interface (TUI)
- AlternateScreen / inline mode

## Files
- `~/.hermes/hermes-agent/ui-tui/src/components/appLayout.tsx`

_Importance: 3 · Confidence: 1_
