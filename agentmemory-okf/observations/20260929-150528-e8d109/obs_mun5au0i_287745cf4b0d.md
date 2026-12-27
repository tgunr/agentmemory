---
type: FileRead
title: ProjectSwitcher component source read
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
resource: agentmemory://observation/obs_mun5au0i_287745cf4b0d
tags: ["React component", "nanostores", "project scope switching", "DropdownMenu", "sidebar statusbar", "fileread"]
timestamp: 2026-09-29T20:45:05.774624+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

Read the ProjectSwitcher component, which is the third scope selector in the sidebar statusbar beside gateway and profile switchers. It reads the authoritative project tree and view-scope pointer so its label agrees with the sidebar's entered project. Picking a project opens a fresh session anchored at that project's root while leaving current chats untouched.

## Facts
- Component exports ProjectSwitcher with optional compact prop
- Reads nanostores $projectTree, $projectScope, $activeGatewayProfile, $profileScope
- Hides (returns null) when profileScope is ALL_PROFILES or active gateway profile normalizes to ALL_PROFILES
- Filters project tree to exclude synthetic Home bucket (isNoProject nodes)
- Selecting a project calls goToProject(id, { newSession: true }) to open a fresh session at project root
- Selecting ALL_PROJECTS calls exitProjectScope() without opening a session
- Uses shadcn/ui DropdownMenu primitives and Button component with i18n via useI18n()

## Concepts
- React component
- nanostores
- project scope switching
- DropdownMenu
- sidebar statusbar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
