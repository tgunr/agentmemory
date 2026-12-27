---
type: FileRead
title: Read project-dropdown-switcher.tsx component
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
resource: agentmemory://observation/obs_muo1fr2f_60dddedceea0
tags: ["nanostores", "React dropdown menu component", "project scope switching", "i18n internationalization", "fileread"]
timestamp: 2026-09-30T11:44:42.949463+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the ProjectSwitcher component source to understand how project scope switching works in the desktop chat sidebar. The component reads project tree and scope from nanostores, hides in All-profiles mode, and opens fresh sessions anchored at project roots when a project is selected.

## Facts
- Component name: ProjectSwitcher, renders a project picker beside gateway/profile switchers in the statusbar
- Reads nanostore state: $projectTree, $projectScope, $activeGatewayProfile, $profileScope
- Returns null (hides) when profileScope or active gateway profile is ALL_PROFILES
- Filters out synthetic Home bucket nodes (isNoProject) from the project list
- Selecting "All projects" calls exitProjectScope(); selecting a real project calls goToProject(id, { newSession: true })
- Uses @/components/ui/dropdown-menu primitives, @/i18n for labels, and @/lib/haptics triggerHaptic('selection')

## Concepts
- nanostores
- React dropdown menu component
- project scope switching
- i18n internationalization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 3 · Confidence: 1_
