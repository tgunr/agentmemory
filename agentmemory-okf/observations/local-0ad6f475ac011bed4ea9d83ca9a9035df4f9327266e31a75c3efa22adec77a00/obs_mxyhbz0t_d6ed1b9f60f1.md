---
type: Search
title: Searched codebase for UI copy strings and project path fields
description: Terminal grep for foldersLabel/addFolderTitle/renameTitle and primary_path/primaryPath usage
resource: agentmemory://observation/obs_mxyhbz0t_d6ed1b9f60f1
tags: ["i18n copy strings", "project dialog components", "primary path data model", "フロントエンド検索", "search"]
timestamp: 2026-12-22T09:06:29.261017+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal search was performed to locate all usages of UI copy strings (foldersLabel, addFolderTitle, renameTitle) and project path fields (primary_path/primaryPath) across the TypeScript/TypeScript-React codebase, excluding test files. The results show these strings are used in project dialog components, session actions menus, pet settings, and profile rename dialogs, while primary_path/primaryPath spans type definitions, project overview components, and multiple store modules. This matters for understanding where project naming/folder UI and primary path data flow through the application.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop/src with exit_code 0 and 2090ms duration
- renameTitle found in project-dialog.tsx:203, session-actions-menu.tsx:1077, pet-settings.tsx:321, rename-profile-dialog.tsx:180
- foldersLabel found in project-dialog.tsx:234
- primary_path/primaryPath references found in types/hermes.ts, app/chat/sidebar/projects/overview-row.tsx, store/projects.ts, store/portal-projects-sync.ts, store/portal-projects.ts, store/gateway-project-looks.ts
- i18n translations for renameTitle exist in plugins/hermes-bots/i18n.ts and language-specific files (es, ar, fr, de, ru, zh, ja, zh-TW)

## Concepts
- i18n copy strings
- project dialog components
- primary path data model
- フロントエンド検索

## Files
- `app/chat/sidebar/project-dialog.tsx`
- `app/chat/sidebar/session-actions-menu.tsx`
- `app/settings/pet-settings.tsx`
- `app/profiles/rename-profile-dialog.tsx`
- `types/hermes.ts`
- `app/chat/sidebar/projects/overview-row.tsx`
- `store/projects.ts`
- `store/portal-projects-sync.ts`
- `store/portal-projects.ts`
- `store/gateway-project-looks.ts`
- `plugins/hermes-bots/i18n.ts`

_Importance: 4 · Confidence: 1_
