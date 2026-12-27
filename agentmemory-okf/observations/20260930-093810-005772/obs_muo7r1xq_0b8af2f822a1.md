---
type: FileRead
title: Read project-dropdown-switcher.tsx component source
description: Project scope selector in chat sidebar status bar
resource: agentmemory://observation/obs_muo7r1xq_0b8af2f822a1
tags: ["Project scope switcher", "nanostores React integration", "shadcn/ui dropdown menu", "project tree filtering", "fileread"]
timestamp: 2026-09-30T14:41:27.946295+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

Read the ProjectSwitcher component that renders the third scope selector beside gateway/profile switchers. It derives its label from the shared $projectTree/$projectScope stores, hides in all-profiles mode, and opens a fresh session anchored at the chosen project root without disturbing current chats.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Component exports ProjectSwitcher with optional compact prop
- Reads nanostores: $projectTree, $projectScope, $activeGatewayProfile, $profileScope
- Hides itself (returns null) when profileScope or gatewayProfile is ALL_PROFILES
- Filters project tree nodes where node.isNoProject to exclude the synthetic Home bucket
- Selecting ALL_PROJECTS calls exitProjectScope(); selecting a project calls goToProject(id, { newSession: true })
- Calls triggerHaptic('selection') on every project choice
- Uses shadcn/ui DropdownMenu primitives and a Button trigger with label from i18n copy.projectSwitcher
- Compact mode applies h-full max-w-40 and tiny text styling

## Concepts
- Project scope switcher
- nanostores React integration
- shadcn/ui dropdown menu
- project tree filtering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
