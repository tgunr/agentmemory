---
type: CommandRun
title: Found ProjectSwitcher usage in status bar hook
description: Searched desktop app src for ProjectSwitcher references excluding its definition
resource: agentmemory://observation/obs_muo0sl8h_b467dc08ec59
tags: ["ProjectSwitcher component", "status bar items hook", "desktop app shell", "commandrun"]
timestamp: 2026-09-30T11:26:42.302599+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A grep search across the desktop app's TypeScript/TSX source revealed that ProjectSwitcher, defined in src/app/chat/sidebar/project-dropdown-switcher.tsx, is used only once outside its own file: imported and rendered as a compact component in the status bar hook at src/app/shell/hooks/use-statusbar-items.tsx, lines 7 and 506. This identifies the single integration point for the project switcher in the shell UI.

## Facts
- ProjectSwitcher is imported at line 7 of src/app/shell/hooks/use-statusbar-items.tsx
- ProjectSwitcher is rendered compact at line 506 in the same file via a status bar item render callback
- The only consumer outside its own definition file (src/app/chat/sidebar/project-dropdown-switcher.tsx) is use-statusbar-items.tsx
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop with exit code 0

## Concepts
- ProjectSwitcher component
- status bar items hook
- desktop app shell

## Files
- `src/app/shell/hooks/use-statusbar-items.tsx`
- `src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 5 · Confidence: 1_
