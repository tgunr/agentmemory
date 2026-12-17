---
type: Search
title: Search for project movement logic
description: Grepping for project relocation and empty project state keywords
resource: agentmemory://observation/obs_mwi2npr6_af7de8df6df9
tags: ["Drag and drop session management", "i18n localization", "Project relocation logic", "переместить в проект", "search"]
timestamp: 2026-11-15T16:51:41.724860+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 4
confidence: 1
---
# Summary

The search identified the specific files and lines responsible for handling the "Move to project" functionality and the state where no other projects exist. This provides a roadmap for tracing the session movement logic from the UI down to the drag-and-drop implementation.

## Facts
- Identified 'moveToProject' and 'moveNoProjects' usage in UI components and logic
- Logic resides in session-actions-menu.tsx and session-drag.ts
- Internationalization files (i18n) confirm multi-language support for these terms

## Concepts
- Drag and drop session management
- i18n localization
- Project relocation logic
- переместить в проект

## Files
- `apps/desktop/src/app/chat/sidebar/session-actions-menu.tsx`
- `apps/desktop/src/app/chat/session-drag.ts`
- `apps/desktop/src/i18n/en_projects.ts`
- `apps/desktop/src/i18n/ru_projects.ts`
- `apps/desktop/src/i18n/zh_projects.ts`

_Importance: 4 · Confidence: 1_
