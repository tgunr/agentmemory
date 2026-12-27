---
type: CommandRun
title: Inspect statusbar show/hide toggle implementation
description: Grep of statusbar-controls.tsx for toggleLabel, lockedVisible, and hiddenIds
resource: agentmemory://observation/obs_mv2qegzh_bbd78e6f374e
tags: ["statusbar visibility", "React component", "ContextMenu", "toggleLabel", "lockedVisible", "$statusbarHiddenIds", "useStore", "id deduplication", "commandrun"]
timestamp: 2026-10-10T18:32:20.089677+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected the desktop app's statusbar controls to understand how individual status items can be shown or hidden from the right-click menu. The implementation combines per-item toggleLabel and lockedVisible flags with a hiddenIds store, and builds a deduplicated menu from both left and right item clusters. This matters for preserving statusbar customization while avoiding hidden essential controls.

## Facts
- In src/app/shell/statusbar-controls.tsx, the StatusbarItem interface has optional toggleLabel for the status bar's right-click show/hide menu; items without toggleLabel are never listed there and always show, described as the safe default for plugin contributions.
- The same interface has lockedVisible, documented for bar affordances such as command center and update/version pills that must not be hidden from the surface that hides them.
- StatusbarControls reads hiddenIds via useStore($statusbarHiddenIds) and treats an item as visible only when it is not hidden and either lockedVisible, has no toggleLabel, or its id is not in hiddenIds.
- StatusbarVisibilityMenu deduplicates items by id across leftItems and items before rendering checkbox entries, requiring toggleLabel, so a repeated checkbox cannot let one row contradict another.
- The checkbox checked state is item.lockedVisible OR NOT hiddenIds.includes(item.id); the menu also includes a bottom entry for hiding the whole status bar.

## Concepts
- statusbar visibility
- React component
- ContextMenu
- toggleLabel
- lockedVisible
- $statusbarHiddenIds
- useStore
- id deduplication

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 2 · Confidence: 1_
