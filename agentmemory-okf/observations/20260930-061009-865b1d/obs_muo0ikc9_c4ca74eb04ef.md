---
type: FileRead
title: ProjectSwitcher dropdown component
description: apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
resource: agentmemory://observation/obs_muo0ikc9_c4ca74eb04ef
tags: ["project scope switcher", "nanostores React hooks", "dropdown menu component", "per-profile project namespace", "fileread"]
timestamp: 2026-09-30T11:18:54.582291+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The file defines the project scope selector used in the sidebar/statusbar. It stays consistent with the authoritative project tree and view-scope pointer, hides itself in All-profiles mode, excludes the synthetic Home bucket, and opens a fresh session when a project is chosen while leaving existing chats untouched.

## Facts
- Component ProjectSwitcher({ compact }) renders a dropdown of projects beside gateway/profile switchers.
- Reads $projectTree, $projectScope, $activeGatewayProfile, and $profileScope from nanostores.
- Returns null in All-profiles mode because projects are per-profile and there is no single namespace.
- Filters out the synthetic Home bucket via node.isNoProject so only real named/auto projects appear.
- Selecting "All projects" calls exitProjectScope(); selecting a project calls goToProject(id, { newSession: true }).
- Trigger label shows active project label or copy.allProjects; supports compact styling variant.

## Concepts
- project scope switcher
- nanostores React hooks
- dropdown menu component
- per-profile project namespace

## Files
- `apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 3 · Confidence: 1_
