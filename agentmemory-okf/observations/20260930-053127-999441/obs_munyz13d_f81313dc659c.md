---
type: FileRead
title: ProjectSwitcher component read
description: Read project-dropdown-switcher.tsx from desktop app chat sidebar
resource: agentmemory://observation/obs_munyz13d_f81313dc659c
tags: ["React component", "nanostores state management", "project scope switcher", "shadcn/ui dropdown menu", "i18n", "haptics feedback", "fileread"]
timestamp: 2026-09-30T10:35:43.557382+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 4
confidence: 1
---
# Summary

Read the ProjectSwitcher component source, which renders the project picker beside gateway/profile switchers in the statusbar. It reads the authoritative project tree and view-scope pointer, hides itself in All-profiles mode, and opens a fresh session anchored at the selected project's root while leaving current chats untouched.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Component: ProjectSwitcher({ compact = false }) React component
- Uses nanostores: $projectTree, $projectScope, $activeGatewayProfile, $profileScope
- Imports goToProject, ALL_PROJECTS, exitProjectScope from @/store/project-scope and @/store/projects
- Hides (returns null) when profileScope === ALL_PROFILES or gatewayProfile normalizes to ALL_PROFILES
- Filters out synthetic Home bucket via node.isNoProject check
- Calls goToProject(id, { newSession: true }) to open fresh session at project root without touching current chats
- Calls exitProjectScope() when ALL_PROJECTS selected
- Uses shadcn/ui DropdownMenu, Button, Codicon, i18n (useI18n), haptics (triggerHaptic), cn utility

## Concepts
- React component
- nanostores state management
- project scope switcher
- shadcn/ui dropdown menu
- i18n
- haptics feedback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
