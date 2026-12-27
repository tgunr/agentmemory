---
type: Search
title: ProjectSwitcher statusbar item registration
description: In use-statusbar-items.tsx
resource: agentmemory://observation/obs_mun58mgu_ce08d747d2c3
tags: ["statusbar items", "ProjectSwitcher", "project scoping", "search"]
timestamp: 2026-09-29T20:43:22.658068+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 4
confidence: 1
---
# Summary

Search located the statusbar registration of the compact ProjectSwitcher component. It is a locked-visible item with toggleLabel copy.toggleProject, mirroring the profile switcher pattern, and opens a fresh session at the chosen project's root without disturbing current chats.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Pattern searched: project-switcher|ProjectSwitcher compact|toggleProject
- 14 total matches found
- ProjectSwitcher rendered with compact prop as statusbar item
- Item id: 'project-switcher', lockedVisible: true, toggleLabel: copy.toggleProject
- Comment describes it as compact dropdown listing profile's projects; choosing opens fresh session at project root; "All projects" exits scope

## Concepts
- statusbar items
- ProjectSwitcher
- project scoping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
