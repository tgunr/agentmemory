---
type: FileRead
title: Read statusbar-controls.tsx component
description: Hermes desktop app shell status bar controls component
resource: agentmemory://observation/obs_mv2p08uk_eced0643670e
tags: ["React component", "Nanostores state management", "status bar UI", "Tipo de elemento de barra de estado", "fileread"]
timestamp: 2026-10-10T17:53:16.745324+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

Read the statusbar-controls.tsx source file, which implements the StatusbarControls React component and related type definitions for the Hermes desktop shell. The component manages visible/hidden status bar items using Nanostores and supports plugins contributing render functions, menus, and keybind hints.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx
- Defines StatusbarItem and StatusbarMenuItem interfaces for configurable bar items
- Uses Nanostores ($statusbarHiddenIds) via useStore and statusbar-prefs store functions
- StatusbarControls component accepts leftItems and items props, renders footer-based layout
- Imports context-menu, dropdown-menu, tooltip UI components and keybind hint utilities
- Defines STATUSBAR_ACTION_CLASS shared chrome styling for interactive statusbar items

## Concepts
- React component
- Nanostores state management
- status bar UI
- Tipo de elemento de barra de estado

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/statusbar-controls.tsx`

_Importance: 3 · Confidence: 1_
