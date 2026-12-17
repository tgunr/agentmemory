---
type: discovery
title: Inspect project switcher implementation and store structure
description: Reviewing git diff for status bar changes and listing store files
resource: agentmemory://observation/obs_muo0f3fo_e16aa24cf97e
tags: ["React hooks", "status bar", "project scope", "state management", "store pattern", "discovery"]
timestamp: 2026-09-30T11:16:12.704652+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The user inspected a recent commit that implemented a project switcher in the status bar to allow quick context switching between projects. They also performed a directory listing of the store directory to understand the state management architecture.

## Facts
- Commit 1885b3b5b1 added a ProjectSwitcher component to the status bar in use-statusbar-items.tsx
- ProjectSwitcher provides a compact dropdown to list projects from the active profile's projectTree
- Selecting a project opens a fresh session anchored at the project's root
- The src/store/ directory contains numerous domain-specific stores (e.g., active-work, agent-notices, approval-mode, artifacts, composer-status)

## Concepts
- React hooks
- status bar
- project scope
- state management
- store pattern

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/store/`

_Importance: 4 · Confidence: 1_
