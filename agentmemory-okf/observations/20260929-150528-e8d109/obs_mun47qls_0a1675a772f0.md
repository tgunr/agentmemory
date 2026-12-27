---
type: FileRead
title: Read statusbar-controls.tsx component source
description: Hermes desktop app shell status bar controls
resource: agentmemory://observation/obs_mun47qls_0a1675a772f0
tags: ["React TypeScript component", "nanostores state management", "status bar UI", "context menu", "dropdown menu", "tooltip", "fileread"]
timestamp: 2026-09-29T20:14:41.770827+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

Read the source of statusbar-controls.tsx, which implements the desktop shell's status bar control strip. The file defines the StatusbarItem data model and the StatusbarControls React component that renders left/right item groups, integrates with nanostore-based visibility preferences, and supports contextual menus, tooltips, keybind hints, and plugin-provided render functions.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx
- Defines StatusbarMenuItem, StatusbarItem, StatusbarSelectModifiers TypeScript interfaces
- StatusbarControls component accepts leftItems and items arrays of StatusbarItem
- Uses nanostores ($statusbarHiddenIds) and store functions from @/store/statusbar-prefs for visibility toggling
- Supports item variants: action, link, menu, text; plus render escape hatch, menuItems, menuContent, onSelect, actionId, lockedVisible
- Imports UI primitives from @/components/ui (context-menu, dropdown-menu, tooltip) and contrib boundary

## Concepts
- React TypeScript component
- nanostores state management
- status bar UI
- context menu
- dropdown menu
- tooltip

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`

_Importance: 2 · Confidence: 1_
