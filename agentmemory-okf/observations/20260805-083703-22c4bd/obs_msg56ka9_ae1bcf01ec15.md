---
type: CommandRun
title: Search for todo/kanban/tasks references in desktop source
description: Terminal grep scan of ~/.hermes/hermes-agent/apps/desktop/src for task-related TypeScript/TSX files
resource: agentmemory://observation/obs_msg56ka9_ae1bcf01ec15
tags: ["grep -ril file search", "TypeScript/React TSX components", "todo/kanban/task tracking terminology", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-05T13:47:58.398815+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 2
confidence: 1
---
# Summary

A terminal grep was run to locate TypeScript/TSX files mentioning todo, kanban, or tasks within the Hermes desktop app source. The scan found 76 such files across types, routes, composer, session streams, and sidebar components, indicating task-related terminology is broadly distributed in the codebase.

## Facts
- Command confirmed source directory exists: SRC EXISTS, cwd /Users/davec/.hermes/hermes-agent/apps/desktop/src
- 76 files touch todo/kanban/tasks terminology (grep -ril over *.tsx and *.ts)
- Key matches include ./types/hermes.ts, ./app/routes.ts, ./app/chat/session-tile-actions.ts, ./app/contrib/wiring.tsx, ./app/session/hooks/use-message-stream/index.ts, and ./app/session/hooks/use-message-stream/todo-cleanup.test.tsx
- Composer-related matches: ./app/chat/composer/index.tsx, ./app/chat/composer/status-stack/index.tsx, ./app/chat/composer/status-stack/status-row.tsx, ./app/chat/composer/hooks/use-micro-actions.ts, ./app/chat/composer/contrib.ts
- Session/sidebar matches: ./app/chat/sidebar/sessions-section.tsx, ./app/chat/sidebar/projects/workspace-group.tsx, ./app/chat/sidebar/projects/workspace-groups.ts, ./app/chat/sidebar/projects/entered-content.tsx

## Concepts
- grep -ril file search
- TypeScript/React TSX components
- todo/kanban/task tracking terminology
- Hermes desktop app

## Files
- `./types/hermes.ts`
- `./app/routes.ts`
- `./app/chat/session-tile-actions.ts`
- `./app/contrib/wiring.tsx`
- `./app/session/hooks/use-message-stream/index.ts`
- `./app/session/hooks/use-message-stream/todo-cleanup.test.tsx`
- `./app/chat/composer/index.tsx`
- `./app/chat/composer/status-stack/index.tsx`
- `./app/chat/composer/status-stack/status-row.tsx`
- `./app/chat/composer/hooks/use-micro-actions.ts`
- `./app/chat/composer/contrib.ts`
- `./app/chat/sidebar/sessions-section.tsx`
- `./app/chat/sidebar/projects/workspace-group.tsx`
- `./app/chat/sidebar/projects/workspace-groups.ts`
- `./app/chat/sidebar/projects/entered-content.tsx`

_Importance: 2 · Confidence: 1_
