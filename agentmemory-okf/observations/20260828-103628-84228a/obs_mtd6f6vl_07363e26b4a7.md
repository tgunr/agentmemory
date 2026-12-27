---
type: FileRead
title: Read profile-switcher.tsx gateway agent tiles
description: Lines 950–1110 of fleet sidebar profile switcher component
resource: agentmemory://observation/obs_mtd6f6vl_07363e26b4a7
tags: ["React context menu popover tooltip", "Fleet gateway profile switcher UI", "TypeScript React component props", "fileread"]
timestamp: 2026-08-28T16:39:04.590352+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

Read the profile-switcher.tsx component showing how gateway agents are rendered as RestSquare tiles within a fleet sidebar. The component handles active state via pendingRoute, delegates color picking through onRecolor, and uses localized gateway labels to differentiate profiles on different machines.

## Facts
- Component renders FleetDivider for gateway connection and maps group.named agents to RestSquare tiles
- Pending route state compared via fleetRouteKey(connectionId, profile) to highlight active agent
- RestSquare is an at-rest profile tile without drag-reorder or hold-to-recolor, using Popover/ContextMenu/Tooltip with TooltipTrigger
- RestSquare label uses i18n p.fleet.onGateway(agent.profile, agent.connectionLabel) to distinguish same-named profiles across machines
- pickColor callback calls onRecolor(next), closes picker, and triggers haptic selection feedback

## Concepts
- React context menu popover tooltip
- Fleet gateway profile switcher UI
- TypeScript React component props

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`

_Importance: 3 · Confidence: 1_
