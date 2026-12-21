---
type: CommandRun
title: Searched project switching code in desktop app
description: grep for setActiveProject/activeProjectId across TypeScript files
resource: agentmemory://observation/obs_mxw0171p_5c19aaeca7f5
tags: ["project state management", "setActiveProject", "activeProjectId store", "projet actif", "commandrun"]
timestamp: 2026-12-20T15:26:40.621924+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A grep command located all project-switching-related code in the Hermes desktop agent source. The pattern uses a store-derived $activeProjectId and a setActiveProject action, appearing in sidebar components, project menu, overview rows, and session sections, with corresponding tests mocking the action and asserting state changes.

## Facts
- Command searched ~/.hermes/hermes-agent/apps/desktop/src for project switching patterns
- Found $activeProjectId store and setActiveProject action used across sidebar, portal, projects, and sessions-section files
- Key files: app/chat/sidebar/index.tsx, portal/portal-agent-projects.tsx, projects/model.ts, projects/project-menu.tsx, sessions-section.tsx
- Tests mock setActiveProject and assert $activeProjectId state transitions
- Project menu supports setting active project via setActiveProject(project.id) or null

## Concepts
- project state management
- setActiveProject
- activeProjectId store
- projet actif

## Files
- `app/chat/sidebar/index.tsx`
- `app/chat/sidebar/portal/portal-agent-projects.tsx`
- `app/chat/sidebar/projects/model.ts`
- `app/chat/sidebar/projects/project-menu.tsx`
- `app/chat/sidebar/sessions-section.tsx`

_Importance: 5 · Confidence: 1_
