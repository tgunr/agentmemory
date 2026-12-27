---
type: FileRead
title: ProjectSwitcher dropdown component
description: Desktop chat sidebar project scope selector
resource: agentmemory://observation/obs_muo1ri7y_62952c5bb270
tags: ["project scope", "nanostores", "React dropdown menu", "session management", "fileread"]
timestamp: 2026-09-30T11:53:51.350109+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read the ProjectSwitcher component, a statusbar dropdown that mirrors the sidebar's project tree and view-scope. It stands down in All-profiles mode, lists real projects (excluding the synthetic Home bucket), and opening a project starts a fresh session via goToProject while "All projects" exits scope. Output was truncated mid-render.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Exports ProjectSwitcher({ compact? }) component
- Uses nanostores: $projectTree, $projectScope, $activeGatewayProfile, $profileScope
- Filters out isNoProject nodes; hides entirely in All-profiles mode
- Choosing project calls goToProject(id, { newSession: true }); "All projects" calls exitProjectScope()
- Trigger label shows active project label or copy.allProjects

## Concepts
- project scope
- nanostores
- React dropdown menu
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
