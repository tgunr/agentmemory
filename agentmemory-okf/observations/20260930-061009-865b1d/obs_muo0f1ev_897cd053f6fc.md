---
type: FileRead
title: Read ProjectSwitcher Component
description: Inspecting project scope and selection logic
resource: agentmemory://observation/obs_muo0f1ev_897cd053f6fc
tags: ["nanostores", "React state management", "Project scope", "Session management", "fileread"]
timestamp: 2026-09-30T11:16:10.084611+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The agent read the first 160 lines of the ProjectSwitcher component to understand how project selection interacts with profiles and session management. This helps clarify how switching projects affects the current application state and session lifecycle.

## Facts
- Component uses nanostores ($projectTree, $projectScope, $activeGatewayProfile, $profileScope) for state management.
- Project switcher is hidden when in 'All profiles' mode.
- Selecting a project triggers `goToProject(id, { newSession: true })` which starts a fresh session.
- 'All projects' option calls `exitProjectScope()`.
- The component filters out synthetic 'Home' buckets (node.isNoProject).

## Concepts
- nanostores
- React state management
- Project scope
- Session management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 4 · Confidence: 1_
