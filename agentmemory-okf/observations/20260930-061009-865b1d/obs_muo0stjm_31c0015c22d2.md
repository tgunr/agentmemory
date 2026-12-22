---
type: FileRead
title: Project switcher component for statusbar scope selector
description: Reads sidebar project-dropdown-switcher.tsx in the desktop app
resource: agentmemory://observation/obs_muo0stjm_31c0015c22d2
tags: ["project scope switcher", "nanostores", "React TypeScript component", "shadcn dropdown menu", "i18n labels", "haptic feedback", "fileread"]
timestamp: 2026-09-30T11:26:53.071536+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

The read shows the project picker beside the gateway/profile switchers in the statusbar. It stays consistent with the sidebar by sharing the authoritative project tree and view-scope pointer, and opening a project starts a fresh anchored session. It hides in All-profiles mode because projects belong to one profile.

## Facts
- File is a React/TypeScript component named ProjectSwitcher with optional compact prop, located at /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Uses useStore from @nanostores/react and stores $projectTree, $projectScope, $activeGatewayProfile, and $profileScope; imports ALL_PROFILES, ALL_PROJECTS, normalizeProfileKey, goToProject, openProjectCreate, exitProjectScope from local stores
- Renders a DropdownMenu trigger Button with role group, data-slot project-switcher, and aria-label combining copy.title and triggerLabel
- Filters the project tree with node => !node.isNoProject, excluding the synthetic Home bucket that has no root for anchoring a new session
- Switcher returns null in All-profiles mode when profileScope or normalized gateway profile equals ALL_PROFILES, because projects are per-profile and no single namespace exists
- Active selection is undefined when scope equals ALL_PROJECTS; otherwise the project node matching scope, with value defaulting to ALL_PROJECTS and label defaulting to copy.allProjects
- Choosing a project triggers haptic selection then calls goToProject(id, { newSession: true }), opening a fresh session at the project root without touching current chats; choosing ALL_PROJECTS calls exitProjectScope and opens nothing
- Component also imports Button, Codicon, DropdownMenu components, useI18n from @/i18n, triggerHaptic from @/lib/haptics, and cn from @/lib/utils

## Concepts
- project scope switcher
- nanostores
- React TypeScript component
- shadcn dropdown menu
- i18n labels
- haptic feedback

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 2 · Confidence: 1_
