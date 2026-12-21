---
type: file_write
title: ProjectSwitcher component written
description: chat/sidebar/project-dropdown-switcher.tsx
resource: agentmemory://observation/obs_mun4dq94_912a6148fad3
tags: ["React component", "nano stores", "project scope switcher", "dropdown menu", "TypeScript", "file_write"]
timestamp: 2026-09-29T20:19:21.250434+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

A new React TypeScript component ProjectSwitcher was written to the chat sidebar. It acts as the third scope selector beside gateway and profile switchers, rendering a dropdown of per-profile projects. Selecting a project opens a fresh session at that project's root while leaving current chats untouched; choosing "All projects" exits the scope. The component hides itself in all-profiles mode where no single project namespace exists.

## Facts
- Resolved path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx
- Bytes written: 5944; verified: true; lint skipped (no linter for .tsx)
- Exports ProjectSwitcher({ compact }) React component reading $projectTree, $projectScope, $activeGatewayProfile, $profileScope from nano stores
- Picking a project calls goToProject(id, { newSession: true }) to open a fresh session without touching current chats
- "All projects" calls exitProjectScope(); component returns null when profileScope === ALL_PROFILES
- Filters out synthetic Home bucket (isNoProject) from the project list
- Uses DropdownMenu, Button, Codicon, cn, useI18n, triggerHaptic from the app's design system

## Concepts
- React component
- nano stores
- project scope switcher
- dropdown menu
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`

_Importance: 5 · Confidence: 1_
