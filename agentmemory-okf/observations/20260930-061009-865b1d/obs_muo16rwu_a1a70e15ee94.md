---
type: FileRead
title: ProjectSwitcher component source read
description: Read project-dropdown-switcher.tsx from desktop app chat sidebar
resource: agentmemory://observation/obs_muo16rwu_a1a70e15ee94
tags: ["React component", "nanostores", "project scope", "shadcn/ui dropdown-menu", "i18n", "fileread"]
timestamp: 2026-09-30T11:37:44.139631+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the ProjectSwitcher component source file. It implements the project picker in the statusbar beside gateway/profile switchers, reading project tree and scope from nanostores and opening fresh sessions anchored at project roots when a project is selected.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Component: ProjectSwitcher, a React component using nanostores (useStore) and shadcn/ui dropdown-menu
- Reads authoritative project tree ($projectTree) and view-scope pointer ($projectScope) to match sidebar's entered project
- Picking a project opens a fresh session at project root via goToProject(id, { newSession: true })
- Hides itself in All-profiles mode since projects belong to one profile's projects.db
- Filters out synthetic Home bucket (isNoProject) which has no root to anchor a session
- Supports compact prop and uses triggerHaptic('selection') on choice

## Concepts
- React component
- nanostores
- project scope
- shadcn/ui dropdown-menu
- i18n

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
