---
type: Search
title: Grep search for "folders" in desktop source files
description: Searched apps/desktop/src for files referencing "folders"
resource: agentmemory://observation/obs_mxyhb163_df5b4997c07c
tags: ["grep", "file search", "folders", "TypeScript", "React", "search"]
timestamp: 2026-12-22T09:05:45.387238+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched the hermes-agent desktop source tree for files containing the string "folders". It returned 30 matching TypeScript and TypeScript React files, including plugin-folder-access.tsx, folder navigation in the composer, project worktree tags, and settings constants. The search completed successfully in 505ms, providing a map of code locations relevant to folder functionality.

## Facts
- Command: grep -rn "folders" apps/desktop/src --include=*.tsx --include=*.ts -l | head -30
- Working directory: ~/.hermes/hermes-agent
- Exit code: 0, status: ok, duration: 505ms
- 30 files matched containing "folders" references
- Files span settings, capabilities/plugins, chat sidebar/composer/hooks, and right-sidebar modules

## Concepts
- grep
- file search
- folders
- TypeScript
- React

## Files
- `apps/desktop/src/types/hermes.ts`
- `apps/desktop/src/app/settings/plugin-install-run.ts`
- `apps/desktop/src/app/settings/plugin-install-modal.test.tsx`
- `apps/desktop/src/app/settings/plugin-install-modal.browser.test.tsx`
- `apps/desktop/src/app/settings/constants.ts`
- `apps/desktop/src/app/capabilities/plugins/plugin-folder-access.tsx`
- `apps/desktop/src/app/capabilities/plugins/plugin-folder-access.test.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/portal/portal-project-worktree-tags.ts`
- `apps/desktop/src/app/chat/sidebar/portal/portal-agent-projects.test.tsx`
- `apps/desktop/src/app/chat/sidebar/portal/portal-project-draft-row.test.tsx`
- `apps/desktop/src/app/chat/sidebar/portal/portal-agent-projects.tsx`
- `apps/desktop/src/app/chat/sidebar/portal/portal-project-worktree-tags.test.ts`
- `apps/desktop/src/app/chat/sidebar/project-dialog.test.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/entered-content.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.test.ts`
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/use-gateway-project-tree.test.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `apps/desktop/src/app/chat/sidebar/agent-sections.ts`
- `apps/desktop/src/app/chat/sidebar/project-dialog.tsx`
- `apps/desktop/src/app/chat/composer/at-folder-navigation.test.tsx`
- `apps/desktop/src/app/chat/composer/path-refs.ts`
- `apps/desktop/src/app/chat/composer/hooks/use-composer-trigger.ts`
- `apps/desktop/src/app/chat/composer/text-utils.test.ts`
- `apps/desktop/src/app/chat/hooks/use-composer-actions.ts`
- `apps/desktop/src/app/chat/hooks/use-composer-actions.test.ts`
- `apps/desktop/src/app/chat/reuse-draft-tab.ts`
- `apps/desktop/src/app/right-sidebar/index.test.tsx`
- `apps/desktop/src/app/right-sidebar/review/tree-data.test.ts`

_Importance: 4 · Confidence: 1_
