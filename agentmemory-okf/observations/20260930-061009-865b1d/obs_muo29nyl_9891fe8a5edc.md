---
type: Search
title: Explore project switching and session store imports
description: Investigating how project dropdown triggers session changes
resource: agentmemory://observation/obs_muo29nyl_9891fe8a5edc
tags: ["project switching", "session management", "nanostores", "search"]
timestamp: 2026-09-30T12:07:58.602035+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Explored the project dropdown switcher and store dependency graph to understand how project switching interacts with sessions. goToProject with newSession: true creates a fresh session when switching projects while preserving existing chats. projects.ts depends on many stores including session and session-removal.

## Facts
- project-dropdown-switcher.tsx imports goToProject, openProjectCreate from @/store/projects (line 24)
- Line 77: goToProject(id, { newSession: true }) — switching projects creates a new session, current chats untouched
- Line 124: DropdownMenuItem onSelect={() => openProjectCreate()}
- session.ts imports atom, computed from nanostores and storage helpers from @/lib/storage
- projects.ts imports from file-actions, gateway, layout, notifications, profile, project-scope, session, session-removal stores

## Concepts
- project switching
- session management
- nanostores

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dropdown-switcher.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
